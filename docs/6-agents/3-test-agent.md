# 🤖 Test an agent

An agent turn is a model call that can stop, request a tool, and continue with the tool result. OGX runs that loop on the Responses API. This lab gives `qwen25-05b-llmd` one tool, a ticketing MCP server, and checks the response OGX returns. The same server is then attached in Gen AI Studio.

The MCP server is the Hospital IT Ticketing example from the OpenShift AI 3.6 agent tutorial. It exposes `list_tickets`, `get_ticket`, `create_ticket`, and `update_ticket`, and it starts with a few open tickets already loaded. It does not call an external system.

## Deploy the ticketing MCP server

The MCP lifecycle operator, enabled in the first lab, runs this server and checks that the port accepts connections. The network rule allows every pod in `project01-model-deploy`, which includes `qwen-agents` and the Gen AI Studio playground for this project.

1. Create the `MCPServer`:

```bash
cat << 'EOF' | oc apply -f-
apiVersion: mcp.x-k8s.io/v1beta1
kind: MCPServer
metadata:
  name: mcp-ticketing
  namespace: project01-model-deploy
  annotations:
    mcp.opendatahub.io/catalog-server: mcp-ticketing
    mcp.opendatahub.io/display-name: Hospital IT Ticketing
spec:
  source:
    type: ContainerImage
    containerImage:
      ref: quay.io/rh-aiservices-bu/hospital-helpdesk-mcp-ticketing:0.3
  config:
    port: 8080
    path: /mcp
    env:
      - name: HOST
        value: 0.0.0.0
      - name: PORT
        value: "8080"
  network:
    ingressFrom:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: redhat-ods-applications
        podSelector:
          matchLabels:
            app.kubernetes.io/name: mcp-lifecycle-operator
            control-plane: controller-manager
      - podSelector: {}
  runtime:
    replicas: 1
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 500m
        memory: 256Mi
    health:
      readinessProbe:
        tcpSocket:
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 10
EOF
```

2. Wait until the server pod is ready, and confirm the Service port:

```bash
oc get pods -n project01-model-deploy -o wide | grep mcp-ticketing
oc get svc mcp-ticketing -n project01-model-deploy
```

?> ✅ The pod is `1/1` `Running`. The Service `mcp-ticketing` exposes port `8080`.

```text
NAME                             READY   STATUS    RESTARTS   AGE
mcp-ticketing-6f8b9c7d5-xxxxx    1/1     Running   0          45s
```

3. From the OGX pod, confirm the ticketing port is reachable:

```bash
OGX_POD=$(oc get pod -n project01-model-deploy -l app=ogx -o jsonpath='{.items[0].metadata.name}')
oc exec -n project01-model-deploy "${OGX_POD}" -- \
  python -c "import socket; s=socket.create_connection(('mcp-ticketing.project01-model-deploy.svc.cluster.local', 8080), 5); print('mcp port open'); s.close()"
```

?> ✅ The command prints `mcp port open`. A timeout means the `MCPServer` network rule or the Service name does not match this namespace. `oc get svc -n project01-model-deploy` lists the Service the next step must call.

## Register the server with Gen AI Studio

Gen AI Studio lists MCP servers from the ConfigMap `gen-ai-aa-mcp-servers` in `redhat-ods-applications`. The Responses API call in the next section uses the Service URL directly. The ConfigMap is what makes the same server selectable in the playground.

1. Register the server. The key is case-sensitive.

```bash
cat << 'EOF' | oc apply -f-
kind: ConfigMap
apiVersion: v1
metadata:
  name: gen-ai-aa-mcp-servers
  namespace: redhat-ods-applications
data:
  Ticketing-MCP-Server: |
    {
      "url": "http://mcp-ticketing.project01-model-deploy.svc.cluster.local:8080/mcp",
      "description": "Hospital IT ticketing tools: list, get, create, and update tickets."
    }
EOF
```

2. Confirm the key:

```bash
oc get configmap gen-ai-aa-mcp-servers -n redhat-ods-applications \
  -o json | jq -r '.data | keys[]'
```

?> ✅ The list includes `Ticketing-MCP-Server`.

## Run an agent turn

The Responses API is `POST /v1/responses`. The tool entry tells OGX to discover tools on the ticketing server and to let the model call them. Reuse `MODEL_ID` from the previous lab, or resolve it again.

1. Send a prompt that names the tool. The CPU model can take one to two minutes.

```bash
ROUTE=$(oc get route qwen-agents -n project01-model-deploy -o jsonpath='{.spec.host}')
MODEL_ID=$(curl -skS "https://${ROUTE}/v1/models" | jq -r '.data[].id' | grep 'qwen25-05b-llmd' | head -n 1)
echo "MODEL_ID=${MODEL_ID}"

curl -skS --max-time 180 -X POST "https://${ROUTE}/v1/responses" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg model "${MODEL_ID}" '{
    model: $model,
    input: "Use the list_tickets tool and reply with the titles of the open tickets.",
    temperature: 0,
    tools: [
      {
        type: "mcp",
        server_label: "ticketing",
        server_url: "http://mcp-ticketing.project01-model-deploy.svc.cluster.local:8080/mcp"
      }
    ]
  }')" | tee /tmp/qwen-agent-response.json | jq '{status, types: [.output[]?.type]}'
```

?> ✅ `status` is `completed`. `types` includes `message`. When the model uses the server, `types` also includes `mcp_list_tools` or `mcp_call`.

```text
{
  "status": "completed",
  "types": [
    "mcp_list_tools",
    "mcp_call",
    "message"
  ]
}
```

2. Read the assistant text and any tool call:

```bash
jq '{
  text: [.output[]?.content[]?.text // empty],
  tools: [.output[]? | select(.type=="mcp_call") | {name: .name, server: .server_label}]
}' /tmp/qwen-agent-response.json
```

?> ✅ `tools` names `list_tickets` on server `ticketing`, and `text` lists ticket titles from the server. Qwen2.5-0.5B sometimes returns a `message` and an empty `tools` array: the response is still `completed`, and the model wrote about tickets without calling the tool. That result is a property of this model size. The OGX request itself succeeded. Run the command once more, then inspect the saved JSON with `jq . /tmp/qwen-agent-response.json`.

## When the response is an error

| What you see | What to check |
| --- | --- |
| `status` is empty and the body has an `error` key | `jq . /tmp/qwen-agent-response.json`. A connection error names the MCP host. Confirm `oc get svc mcp-ticketing -n project01-model-deploy`. |
| HTTP 404 on `/v1/responses` | The URL must be `https://<route>/v1/responses`. The `/v1` prefix is part of the path. |
| The OGX pod restarts during the call | `oc logs -n project01-model-deploy -l app=ogx --tail=80`. Database authentication failures appear here. |
| `types` is only `message` | The model skipped the tool. Confirm the inference service arguments still contain `--tool-call-parser=hermes`, and that the model pod was `Ready` after that change. |

## Review the agent in the dashboard

The playground uses the same model and the ConfigMap you registered. Label the inference service so the project lists it as an AI asset.

1. Label `qwen25-05b-llmd` and confirm the label:

```bash
oc label llminferenceservice qwen25-05b-llmd -n project01-model-deploy \
  opendatahub.io/genai-asset=true \
  opendatahub.io/dashboard=true \
  --overwrite

oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy -o json \
  | jq -r '.metadata.labels["opendatahub.io/genai-asset"]'
```

?> ✅ The command prints `true`.

2. In the OpenShift AI dashboard, go to **AI hub** → **MCP servers** → **Deployments**. `Hospital IT Ticketing` is listed for `project01-model-deploy` and its status is ready.

3. Open the OpenShift AI dashboard and select the project **project01-model-deploy**.

4. Go to **Gen AI studio** → **AI asset endpoints**. `qwen25-05b-llmd` is listed under models, and `Ticketing-MCP-Server` is listed under MCP servers.

5. Open **Gen AI studio** → **Playground**. Select `qwen25-05b-llmd`. Send: `What is OpenShift? Answer in one sentence.` The reply is a sentence, and the request is served by the model you deployed in Module 5.

6. Enable **Ticketing-MCP-Server** for the playground session. Send: `List the open IT tickets.` When the model calls the tool, the playground shows a tool call to `list_tickets` and a reply that includes the seeded ticket titles.

?> A playground reply with no tool call matches the Responses API result for this 0.5B model: OGX and the MCP server are up, and the model did not choose the tool. The `types` array from the curl step is the record of what the runtime did.
