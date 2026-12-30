# 🤖 Test an agent

An agent turn is a model call that can stop, request a tool, and continue with the tool result. OGX runs that loop for the Playground. This lab deploys the MCP server for Red Hat OpenShift, registers it for Gen AI Studio, and asks the model to list pods, create a small application Deployment, and change that Deployment's CPU and memory.

Use the OpenShift AI dashboard from the previous lab, signed in as the same user, with the project **project01-model-deploy** selected.

## Enable MCP Hub

**AI hub** → **MCP servers** is where this lab checks that the OpenShift MCP server is running. On a DataScienceCluster v3 cluster the page stays hidden until the `aiHub` component is `Managed` and `spec.dashboardConfig.mcpCatalog` is `true`. The first lab already sets the MCP lifecycle operator to `Managed`. `mcpCatalog` defaults to `false`.

1. In the OpenShift console, go to **Ecosystem** → **Installed Operators** → **Red Hat OpenShift AI** → **Data Science Cluster** → `default-dsc` → **YAML**.

2. Under `spec.components`, set both states to `Managed`, then save:

```yaml
spec:
  components:
    aiHub:
      managementState: Managed
    mcplifecycleoperator:
      managementState: Managed
```

3. Apply the same change from the CLI:

```bash
oc patch datasciencecluster default-dsc --type=merge -p \
  '{"spec":{"components":{"aiHub":{"managementState":"Managed"},"mcplifecycleoperator":{"managementState":"Managed"}}}}'
```

4. Wait until the DataScienceCluster returns to `Ready`:

```bash
oc get datasciencecluster default-dsc -o jsonpath='{.status.phase}{"\n"}'
```

?> ✅ The command prints `Ready`.

5. In the OpenShift console search bar, enter `OdhDashboardConfig`. Open that kind, select the project **redhat-ods-applications**, open the instance `odh-dashboard-config`, and select the **YAML** tab. Set `mcpCatalog` to `true`, then save:

```yaml
spec:
  dashboardConfig:
    mcpCatalog: true
```

6. Apply the same change from the CLI and confirm the flag:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"mcpCatalog":true}}}'

oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.mcpCatalog}{"\n"}'
```

?> ✅ The command prints `true`.

7. Reload the OpenShift AI dashboard. In the left navigation, open **AI hub** → **MCP servers**.

?> ✅ The page shows the **Catalog** and **Deployments** tabs. The dashboard picks up `OdhDashboardConfig` within a minute. Reload again when the menu is still the previous one. **Deployments** is empty until the next section creates the OpenShift MCP server.

## Deploy the OpenShift MCP server

The MCP lifecycle operator, enabled in the first lab, runs this server and checks that the port accepts connections. The network rule allows every pod in `project01-model-deploy`, which includes `qwen-agents` and the Gen AI Studio playground for this project.

The catalog default for this server is read-only. This lab turns writes on for `resources_create_or_update` and keeps delete tools off. The ServiceAccount `openshift-mcp` can list pods and create or update Deployments in `project01-model-deploy`. The Playground reaches this server from `gen-ai` in `redhat-ods-applications`, so the network rule allows that pod. The Access token you paste later is a token for `openshift-mcp`.

1. Create the ServiceAccount, its Role, the server config, and the `MCPServer`:

```bash
cat << 'EOF' | oc apply -f-
apiVersion: v1
kind: ServiceAccount
metadata:
  name: openshift-mcp
  namespace: project01-model-deploy
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: openshift-mcp
  namespace: project01-model-deploy
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "create", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: openshift-mcp
  namespace: project01-model-deploy
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: openshift-mcp
subjects:
  - kind: ServiceAccount
    name: openshift-mcp
    namespace: project01-model-deploy
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: openshift-mcp-server-config
  namespace: project01-model-deploy
data:
  config.toml: |
    port = "8080"
    read_only = false
    disable_destructive = false
    toolsets = ["core", "config"]
    disabled_tools = ["resources_delete", "pods_delete", "pods_exec"]

    [[denied_resources]]
    group = ""
    version = "v1"
    kind = "Secret"
---
apiVersion: mcp.x-k8s.io/v1beta1
kind: MCPServer
metadata:
  name: openshift-mcp-server
  namespace: project01-model-deploy
  annotations:
    mcp.opendatahub.io/catalog-server: openshift-mcp-server
    mcp.opendatahub.io/display-name: MCP server for Red Hat OpenShift
spec:
  source:
    type: ContainerImage
    containerImage:
      ref: registry.redhat.io/openshift-mcp/openshift-mcp-server-rhel9:1.0
  config:
    port: 8080
    path: /mcp
    arguments:
      - --config
      - /etc/kubernetes-mcp-server/config.toml
    storage:
      - path: /etc/kubernetes-mcp-server
        permissions: ReadOnly
        source:
          type: ConfigMap
          configMap:
            name: openshift-mcp-server-config
  network:
    ingressFrom:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: redhat-ods-applications
        podSelector:
          matchLabels:
            app.kubernetes.io/name: mcp-lifecycle-operator
            control-plane: controller-manager
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: redhat-ods-applications
        podSelector:
          matchLabels:
            app.kubernetes.io/name: gen-ai
      - podSelector: {}
  runtime:
    replicas: 1
    security:
      serviceAccountName: openshift-mcp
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

2. Confirm the objects:

```bash
oc get sa/openshift-mcp role/openshift-mcp rolebinding/openshift-mcp \
  configmap/openshift-mcp-server-config mcpserver/openshift-mcp-server \
  -n project01-model-deploy
```

?> ✅ Each name is listed. The first start pulls the image, so `openshift-mcp-server` can stay unready for a minute.

3. In the OpenShift AI dashboard, go to **AI hub** → **MCP servers** → **Deployments**.

?> ✅ **MCP server for Red Hat OpenShift** is listed for `project01-model-deploy` and its status is ready. A status that stays pending means the image pull or the readiness probe has not finished. Open the server name and read the status conditions. An image-pull error means the cluster cannot pull `registry.redhat.io/openshift-mcp/openshift-mcp-server-rhel9:1.0`. **Deploy MCP server** stays disabled when the MCP lifecycle operator from the first lab is not `Managed`.

## Register the server with Gen AI Studio

Gen AI Studio lists MCP servers from the ConfigMap `gen-ai-aa-mcp-servers` in `redhat-ods-applications`. The key is the name you select in the Playground. The value is the in-cluster URL of the server you just deployed. Creating this ConfigMap requires a cluster administrator.

1. Register the server. The key is case-sensitive.

```bash
cat << 'EOF' | oc apply -f-
kind: ConfigMap
apiVersion: v1
metadata:
  name: gen-ai-aa-mcp-servers
  namespace: redhat-ods-applications
data:
  OpenShift-MCP-Server: |
    {
      "url": "http://openshift-mcp-server.project01-model-deploy.svc.cluster.local:8080/mcp",
      "description": "OpenShift tools: list pods, and create or update Deployments."
    }
EOF
```

2. Confirm the key:

```bash
oc get configmap gen-ai-aa-mcp-servers -n redhat-ods-applications \
  -o json | jq -r '.data | keys[]'
```

?> ✅ The list includes `OpenShift-MCP-Server`. The value must be valid JSON.

3. In the OpenShift AI dashboard, select the project **project01-model-deploy**.

4. Go to **Gen AI studio** → **AI asset endpoints**.

?> ✅ `qwen25-05b-llmd` is listed under models. When lab 5.6 is complete, `gpt-oss-120b` is listed with the Models-as-a-Service models. `OpenShift-MCP-Server` is listed under MCP servers. A missing model means the AI asset label from the previous lab is absent, or the inference service is not `Ready`. A missing MCP server means the ConfigMap key or namespace does not match this step. Reload the page after the ConfigMap is created.

## Run an agent turn

Enable the OpenShift MCP server in the Playground from the previous lab, confirm the two tools these steps use, set the system instructions, then send the three prompts in order.

Pick the model for each step:

| Step | Model | Why |
| --- | --- | --- |
| 7. List pods | `qwen25-05b-llmd` or `gpt-oss-120b` | One tool call with one argument. Qwen2.5-0.5B handles it. On CPU it takes one to two minutes. |
| 8. Create a Deployment | `gpt-oss-120b`, subscription `gpt-oss-120b-demo` | The tool argument is a whole Deployment. Qwen2.5-0.5B often answers without calling the tool, or writes an argument the API rejects. |
| 9. Change CPU and memory | `gpt-oss-120b`, subscription `gpt-oss-120b-demo` | Same reason as step 8. |

When lab 5.6 isn't complete, use `qwen25-05b-llmd` for every step. Steps 8 and 9 can then take several sends, and some never succeed.

1. Go to **Gen AI studio** → **Playground**.

2. Open the settings panel and select the **MCP** tab.

3. Create a token for the `openshift-mcp` ServiceAccount. It expires after eight hours, and the command prints it once:

```bash
oc create token openshift-mcp -n project01-model-deploy --duration=8h
```

4. Select the checkbox for **OpenShift-MCP-Server**. In **Authorize MCP server**, paste that token into **Access token** and click **Authorize**. Do not type the word `Bearer` in front of it. The token lasts for this browser session. `oc whoami -t` prints your own user token. That token is accepted as you, which is wider than the `openshift-mcp` Role. Use the ServiceAccount token so the agent keeps that Role.

5. Click **View tools** for **OpenShift-MCP-Server**.

?> ✅ The tool list includes `pods_list_in_namespace` and `resources_create_or_update`. An empty list or a connection error means the Playground cannot reach `http://openshift-mcp-server.project01-model-deploy.svc.cluster.local:8080/mcp`. Confirm **MCP server for Red Hat OpenShift** is ready on **AI hub** → **MCP servers** → **Deployments**. A tool list that has `pods_list_in_namespace` and is missing `resources_create_or_update` means the process is still running the image default. The container arguments must be `--config /etc/kubernetes-mcp-server/config.toml`, and that file must set `read_only = false`.

6. Open **Settings** and select the **Prompt** tab. Replace the instructions with this text. You still type ordinary sentences in the chat. These instructions tell the model how to call the MCP server. The Deployment template is YAML text: `gpt-oss-120b` fills it in more reliably than a JSON object.

```text
You operate an OpenShift cluster only by calling tools on the connected OpenShift-MCP-Server. The user writes in ordinary language. You translate that into one tool call. After the tool returns, answer in one or two sentences. If the tool returns an error, say the error and call the tool again with a corrected argument. Never claim a pod or deployment exists unless the tool result says the call succeeded.

Choose the tool this way:
- Pods in one project: pods_list_in_namespace. Set namespace to the project name.
- Pods in every project: pods_list.
- One pod, its logs, or its CPU and memory use: pods_get, pods_log, or pods_top.
- Create or change a Deployment, including its image, replicas, CPU, or memory: resources_create_or_update.
- Change only the replica count: resources_scale.
- Read an existing object before you change it: resources_get.

When you call resources_create_or_update, the resource argument is YAML text. Fill in this template and change nothing else. Copy the image string from the user. Write CPU and memory as Kubernetes quantities such as 50m and 64Mi.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: NAME
  namespace: NAMESPACE
spec:
  replicas: 1
  selector:
    matchLabels:
      app: NAME
  template:
    metadata:
      labels:
        app: NAME
    spec:
      containers:
      - name: NAME
        image: IMAGE
        resources:
          requests:
            cpu: CPU
            memory: MEMORY

Do not add securityContext or any other field that is not in the template. Do not call resources_delete, pods_delete, pods_exec, or configuration_view.
```

7. Select `qwen25-05b-llmd` in the model selector. List the pods in this project. Send:

```text
Use the pods_list_in_namespace tool. List the pods in the project01-model-deploy namespace.
```

?> ✅ The Playground shows a tool call to `pods_list_in_namespace` and a reply that includes pod names from `project01-model-deploy`, including the OGX pod and `openshift-mcp-server`. The request model is `genai-bff-proxy/qwen25-05b-llmd`. A 400 for `sentence-transformers/ibm-granite/granite-embedding-125m-english` means that embedding id is missing from `registered_resources` in the previous lab's override.

8. Switch the model selector to `gpt-oss-120b`. When the Playground asks for a subscription, choose `gpt-oss-120b-demo`. Keep the same instructions and MCP server. Create the application. Send:

```text
Use the resources_create_or_update tool. Create a deployment named simple-app in the project01-model-deploy project with the image registry.access.redhat.com/ubi9/httpd-24 and request 50 millicores of CPU and 64 mebibytes of memory.
```

?> ✅ The Playground shows a tool call to `resources_create_or_update`. Confirm the Deployment from the terminal:

```bash
oc get deployment simple-app -n project01-model-deploy \
  -o jsonpath='{.spec.template.spec.containers[0].resources.requests}{"\n"}'
oc get pods -n project01-model-deploy -o name | grep simple-app
```

The Deployment is listed, the requests are `{"cpu":"50m","memory":"64Mi"}`, and a `simple-app` pod moves to `Running`.

9. Change the CPU and memory. Send:

```text
Use the resources_create_or_update tool. Update the simple-app deployment in the project01-model-deploy project to change the request to 100 millicores of CPU and 128 mebibytes of memory.
```

?> ✅ The Playground shows another tool call to `resources_create_or_update`. Run the requests command again. The output is `{"cpu":"100m","memory":"128Mi"}`, and the Deployment rolls out a new pod.

?> A reply with no tool call means the model wrote an answer without calling the tool. The server is connected when **View tools** listed `pods_list_in_namespace` and `resources_create_or_update`. Confirm the selected model is `gpt-oss-120b`, then send the prompt once more. With `qwen25-05b-llmd` this happens often. `oc get deployment simple-app -n project01-model-deploy` is the record of whether the Deployment changed.

## When the playground does not show a tool call

| What you see | What to check |
| --- | --- |
| **MCP server for Red Hat OpenShift** stays pending on **Deployments** | Open the server and read the status. An image-pull error means the cluster cannot pull `registry.redhat.io/openshift-mcp/openshift-mcp-server-rhel9:1.0`. A probe error means port `8080` is not accepting connections yet. |
| **OpenShift-MCP-Server** is missing from **AI asset endpoints** | The ConfigMap name is `gen-ai-aa-mcp-servers`, the namespace is `redhat-ods-applications`, and the key is `OpenShift-MCP-Server`. Reload **Gen AI studio**. |
| **Authorize** or **View tools** times out | The Playground runs as `gen-ai` in `redhat-ods-applications`. The `MCPServer` ingress rule must select that label, and the URL is `http://openshift-mcp-server.project01-model-deploy.svc.cluster.local:8080/mcp`. |
| `resources_create_or_update` is missing from **View tools** | The server is running the image default, which registers read tools only. `spec.config.arguments` must be `--config /etc/kubernetes-mcp-server/config.toml`, and that file must set `read_only = false`. This image rejects the key `opt_in_tools`. |
| The tool result says the account cannot create or update the Deployment | **Access token** must be the output of `oc create token openshift-mcp -n project01-model-deploy`. The Role `openshift-mcp` is bound to that ServiceAccount. |
| `Error (code 1)` from `resources_create_or_update` | The model called the tool with a deployment the API could not apply. Confirm the **Prompt** tab still contains the system instructions and the model is `gpt-oss-120b`, then send the same sentence again. |
| `[server_error] An unexpected error occurred while generating the response` | The model's tool call arrived with incomplete arguments, which happens now and then with `gpt-oss-120b` and often with `qwen25-05b-llmd`. Send the same sentence again. When it happens on every send, read `oc logs deploy/qwen-agents -n project01-model-deploy --tail=50`. |
| `upstream unreachable` and `x509` | The `https` listener of `maas-default-gateway` still serves the service CA certificate. Apply the `Gateway` from lab 5.1 again. |
| `simple-app` stays pending | The image is `registry.access.redhat.com/ubi9/httpd-24`. Read the pod events with `oc describe deployment simple-app -n project01-model-deploy`. |
| HTTP 404 and the model id contains `vllm-inference` | The server is running the image default config. Confirm `overrideConfig` on the `OGXServer` and the label `ogx.io/watch=true` on `qwen-agents-config`. |
| HTTP 400 for the granite embedding model | The previous lab's model list must include `sentence-transformers/ibm-granite/granite-embedding-125m-english`. |
| The reply has text and no tool call | **View tools** already listed the tool named in the prompt. Qwen2.5-0.5B often answers without calling the tool. Use `gpt-oss-120b` for steps 8 and 9, and send the prompt again. |

The next lab installs MLflow and stores these Playground instructions in the prompt registry. Leave the **Prompt** tab as it is.
