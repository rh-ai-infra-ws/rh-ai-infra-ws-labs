# 🚀 Deploy an OGX server for the Module 5 models

This lab turns on tool calling for `qwen25-05b-llmd`, creates a database for OGX, and deploys an `OGXServer`. The server sends model calls through the Gen AI Studio backend, so it can use `qwen25-05b-llmd` and, if you completed lab 5.6, `gpt-oss-120b`. The last step opens the Playground in the OpenShift AI dashboard and checks that each model answers.

## Enable tool calling on qwen25-05b-llmd

Qwen2.5 emits tool calls in the Hermes format. vLLM turns those into structured `tool_calls` when the server is started with `--enable-auto-tool-choice` and `--tool-call-parser=hermes`. The Module 5 deployment does not set those arguments yet.

1. Read the current arguments:

```bash
oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy \
  -o jsonpath='{.spec.template.containers[0].args}{"\n"}'
```

2. Append the two arguments when `tool-call-parser=hermes` is absent:

```bash
if oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy \
    -o jsonpath='{.spec.template.containers[0].args}' | grep -q 'tool-call-parser=hermes'; then
  echo "Tool calling arguments are already set"
else
  oc patch llminferenceservice qwen25-05b-llmd -n project01-model-deploy --type=json -p='[
    {"op":"add","path":"/spec/template/containers/0/args/-","value":"--enable-auto-tool-choice"},
    {"op":"add","path":"/spec/template/containers/0/args/-","value":"--tool-call-parser=hermes"}
  ]'
fi
```

3. Wait until the inference service is `Ready` again. The model pod restarts and reloads the weights. On CPU this often takes several minutes.

```bash
oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy
oc get pods -n project01-model-deploy -l app.kubernetes.io/name=qwen25-05b-llmd
```

?> ✅ `READY` is `True`, and the model pod is `2/2` `Running`. Continue only after both are true. A pod stuck in `CrashLoopBackOff` is usually an argument the vLLM image rejected. Read the log with `oc logs -n project01-model-deploy -l app.kubernetes.io/name=qwen25-05b-llmd -c main --tail=50`.

## Create the OGX database

OGX stores responses and conversation state in PostgreSQL. Module 5 already runs PostgreSQL 16 in `maas-postgres`. The `maas` role is the application user for Models-as-a-Service and cannot create roles. The container's `postgres` role is the administrator. Inside the pod, local peer authentication accepts `psql -U postgres`.

This lab adds a database and a user for OGX on that instance, and a Secret in the model project.

1. Create the role as `postgres`. When PostgreSQL reports `role "ogx" already exists`, continue.

```bash
oc exec -n maas-postgres deployment/postgres -- \
  psql -U postgres -d postgres -c "CREATE USER ogx WITH PASSWORD 'ogx-lab';"
```

2. Create the database. When PostgreSQL reports `database "ogx" already exists`, continue.

```bash
oc exec -n maas-postgres deployment/postgres -- \
  psql -U postgres -d postgres -c "CREATE DATABASE ogx OWNER ogx;"
```

3. Allow `ogx` to create tables in the `public` schema:

```bash
oc exec -n maas-postgres deployment/postgres -- \
  psql -U postgres -d ogx -c "GRANT ALL ON SCHEMA public TO ogx;"
```

Expected output:

```text
GRANT
```

4. Open a session as `ogx` and confirm the database:

```bash
oc exec -n maas-postgres deployment/postgres -- \
  psql "postgresql://ogx:ogx-lab@127.0.0.1:5432/ogx" -c "SELECT current_user, current_database();"
```

Expected output:

```text
 current_user | current_database
--------------+------------------
 ogx          | ogx
(1 row)
```

5. Store the password in the same namespace as the `OGXServer`:

```bash
cat << 'EOF' | oc apply -f-
apiVersion: v1
kind: Secret
metadata:
  name: ogx-postgres
  namespace: project01-model-deploy
stringData:
  password: ogx-lab
EOF
```

6. Confirm the Secret key:

```bash
oc get secret ogx-postgres -n project01-model-deploy -o json | jq -r '.data | keys[]'
```

?> ✅ The command prints `password`.

## Deploy the OGXServer

The Playground always sends a model to OGX as `genai-bff-proxy/<model-id>`. The default `rh` image config has no provider with that id, so this lab overrides the config.

In the override, `genai-bff-proxy` is a `remote::passthrough` provider. It sends every model call to the Gen AI Studio backend proxy at `https://<dashboard-host>/gen-ai/api/v1/genai-proxy/ns/project01-model-deploy`. For each call, the backend looks up the model's endpoint and credentials:

- `qwen25-05b-llmd` is an AI asset in the project. The backend calls it through the MaaS gateway listener `https-internal` with the user's token.
- `gpt-oss-120b` is a Models-as-a-Service model from lab 5.6. The backend calls it through the MaaS gateway listener `https`, with a token for the subscription selected in the Playground.

OGX stores no model URL and no API key. The `forward_headers` pass the selected subscription and model source type from the Playground request to the backend. `GENAI_PROXY_URL` in the server manifest holds the proxy URL for this project.

The Playground also creates a vector store with the embedding model `sentence-transformers/ibm-granite/granite-embedding-125m-english`. The image doesn't register that model, so the create returns 400. The override registers the granite embedding model and a local FAISS store for the vector-store call.

The operator writes a network policy for the server from `spec.network.policy.ingress`, and only from that list. The manifest allows four sources on port 8321: the OpenShift router, for the Route in the next lab; `redhat-ods-applications`, where the Gen AI Studio backend calls the server; `project01-model-deploy`; and user workload monitoring.

1. Create the override. The ConfigMap label `ogx.io/watch=true` makes the operator reload the server when the file changes.

```bash
oc create configmap qwen-agents-config -n project01-model-deploy \
  --from-file=config.yaml=/dev/stdin \
  --dry-run=client -o yaml << 'EOF' | oc apply -f-
version: "2"
image_name: rh
apis:
  - responses
  - inference
  - tool_runtime
  - vector_io
  - files
providers:
  inference:
    - provider_id: genai-bff-proxy
      provider_type: remote::passthrough
      config:
        base_url: ${env.GENAI_PROXY_URL}
        api_key: ""
        forward_headers:
          maas_subscription: X-MaaS-Subscription
          inference_model_source_type: X-Inference-Model-Source-Type
          traceparent: traceparent
          tracestate: tracestate
          baggage: baggage
    - provider_id: sentence-transformers
      provider_type: inline::sentence-transformers
      config: {}
  vector_io:
    - provider_id: faiss
      provider_type: inline::faiss
      config:
        persistence:
          backend: kv_default
          namespace: vector_io::faiss
  responses:
    - provider_id: meta-reference
      provider_type: inline::builtin
      config:
        persistence:
          agent_state:
            backend: kv_default
            namespace: agents::meta_reference
          responses:
            backend: sql_default
            table_name: agents_responses
            max_write_queue_size: 10000
            num_writers: 4
  tool_runtime:
    - provider_id: model-context-protocol
      provider_type: remote::model-context-protocol
      config: {}
    - provider_id: file-search
      provider_type: inline::file-search
      config: {}
  files:
    - provider_id: meta-reference-files
      provider_type: inline::localfs
      config:
        storage_dir: /.ogx/files
        metadata_store:
          backend: sql_default
          table_name: files_metadata
storage:
  backends:
    kv_default:
      type: kv_postgres
      host: ${env.POSTGRES_HOST}
      port: ${env.POSTGRES_PORT:=5432}
      db: ${env.POSTGRES_DB}
      user: ${env.POSTGRES_USER}
      password: ${env.POSTGRES_PASSWORD}
      table_name: ogx_kvstore
    sql_default:
      type: sql_postgres
      host: ${env.POSTGRES_HOST}
      port: ${env.POSTGRES_PORT:=5432}
      db: ${env.POSTGRES_DB}
      user: ${env.POSTGRES_USER}
      password: ${env.POSTGRES_PASSWORD}
  stores:
    metadata:
      backend: kv_default
      namespace: registry
    inference:
      table_name: inference_store
      backend: sql_default
    conversations:
      table_name: openai_conversations
      backend: sql_default
    vector_stores:
      backend: sql_default
      table_name: vector_store_metadata
registered_resources:
  models:
    - provider_id: sentence-transformers
      model_id: ibm-granite/granite-embedding-125m-english
      provider_model_id: ibm-granite/granite-embedding-125m-english
      model_type: embedding
      metadata:
        embedding_dimension: 768
  vector_dbs: []
vector_stores:
  default_provider_id: faiss
  default_embedding_model:
    provider_id: sentence-transformers
    model_id: ibm-granite/granite-embedding-125m-english
server:
  port: 8321
EOF
oc label configmap qwen-agents-config -n project01-model-deploy ogx.io/watch=true --overwrite
```

2. Store the Gen AI Studio backend proxy URL for this project. The host is the OpenShift AI dashboard host:

```bash
DASHBOARD_HOST=$(oc get gatewayconfig default-gateway -o jsonpath='{.status.domain}')
GENAI_PROXY_URL="https://${DASHBOARD_HOST}/gen-ai/api/v1/genai-proxy/ns/project01-model-deploy"
echo "${GENAI_PROXY_URL}"
```

Expected output:

```text
https://rh-ai.apps.<cluster-domain>/gen-ai/api/v1/genai-proxy/ns/project01-model-deploy
```

3. Create the server. `overrideConfig` mounts the ConfigMap. The first ingress rule is the router. The second rule is the dashboard, this project, and monitoring. Without the second rule, the Playground reports **You need at least one model**.

```bash
cat << EOF | oc apply -f-
apiVersion: ogx.io/v1beta1
kind: OGXServer
metadata:
  name: qwen-agents
  namespace: project01-model-deploy
  labels:
    app: ogx
    opendatahub.io/dashboard: "true"
spec:
  distribution:
    name: rh
  overrideConfig:
    name: qwen-agents-config
    key: config.yaml
  network:
    policy:
      ingress:
        - from:
            - namespaceSelector:
                matchLabels:
                  policy-group.network.openshift.io/ingress: ""
          ports:
            - protocol: TCP
              port: 8321
        - from:
            - namespaceSelector:
                matchLabels:
                  kubernetes.io/metadata.name: redhat-ods-applications
            - namespaceSelector:
                matchLabels:
                  kubernetes.io/metadata.name: project01-model-deploy
            - namespaceSelector:
                matchLabels:
                  kubernetes.io/metadata.name: openshift-user-workload-monitoring
          ports:
            - protocol: TCP
              port: 8321
  workload:
    replicas: 1
    resources:
      requests:
        cpu: 250m
        memory: 1Gi
      limits:
        cpu: "2"
        memory: 4Gi
    storage:
      size: 10Gi
    overrides:
      env:
        - name: GENAI_PROXY_URL
          value: ${GENAI_PROXY_URL}
        - name: POSTGRES_HOST
          value: postgres.maas-postgres.svc.cluster.local
        - name: POSTGRES_PORT
          value: "5432"
        - name: POSTGRES_DB
          value: ogx
        - name: POSTGRES_USER
          value: ogx
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: ogx-postgres
              key: password
EOF
```

4. Wait for the pod. The first start pulls the OGX image and initializes the database.

```bash
oc get pods -n project01-model-deploy -l app=ogx
oc get pvc -n project01-model-deploy
```

?> ✅ The OGX pod is `1/1` `Running`, and its PVC is `Bound`. A PVC stuck in `Pending` means the project has no StorageClass that can satisfy a 10Gi claim.

```text
NAME                          READY   STATUS    RESTARTS   AGE
qwen-agents-7c9d8b6f5-xxxxx   1/1     Running   0          3m
```

5. Confirm the server finished startup:

```bash
oc logs -n project01-model-deploy -l app=ogx --tail=30 | grep -E 'Uvicorn running|Application startup complete|error|Error'
```

?> ✅ The log contains `Application startup complete` and `Uvicorn running` on port `8321`. A password-authentication error means the Secret and the database role disagree. A `GENAI_PROXY_URL` error means the variable was empty when you applied the server. Repeat steps 2 and 3.

6. Read the in-cluster URL the operator published:

```bash
oc get ogxserver qwen-agents -n project01-model-deploy -o jsonpath='{.status.serviceURL}{"\n"}'
```

Expected output:

```text
http://qwen-agents-service.project01-model-deploy.svc.cluster.local:8321
```

?> ✅ The host is `qwen-agents-service` and the port is `8321`.

7. List the model ids from inside the pod. The Route is created in the next lab.

```bash
oc exec -n project01-model-deploy deploy/qwen-agents -- \
  python -c 'import json,urllib.request; data=json.load(urllib.request.urlopen("http://127.0.0.1:8321/v1/models", timeout=30)); print("\n".join(m["id"] for m in data["data"]))'
```

?> ✅ The list includes `genai-bff-proxy/qwen25-05b-llmd` and `sentence-transformers/ibm-granite/granite-embedding-125m-english`. `gpt-oss-120b` can be missing from this list. The Playground still offers it, and OGX passes it to the backend. A missing chat id means the backend proxy is unreachable. Check `GENAI_PROXY_URL` and the second ingress rule. An id that starts with `vllm-inference/` means the pod is still running the image default config. Confirm `overrideConfig` on the `OGXServer` and that the ConfigMap has the label `ogx.io/watch=true`.

## Test the models in the Playground

The Playground is the chat page in the OpenShift AI dashboard. `qwen25-05b-llmd` appears there after the inference service is marked as an AI asset. The previous lab already confirmed that **Gen AI studio** is in the left navigation.

1. Label the inference service and confirm the label:

```bash
oc label llminferenceservice qwen25-05b-llmd -n project01-model-deploy \
  opendatahub.io/genai-asset=true \
  opendatahub.io/dashboard=true \
  --overwrite

oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy -o json \
  | jq -r '.metadata.labels["opendatahub.io/genai-asset"]'
```

?> ✅ The command prints `true`.

2. Print the dashboard address:

```bash
echo "https://$(oc get gatewayconfig default-gateway -o jsonpath='{.status.domain}')"
```

3. Open that address in a browser. Log in with the same OpenShift user, and select the project **project01-model-deploy**.

4. Go to **Gen AI studio** → **AI asset endpoints** and open the **Models** tab.

?> ✅ `qwen25-05b-llmd` is listed. An empty Models tab means the label from step 1 is missing, or the inference service is not `Ready`. When lab 5.6 is complete, `gpt-oss-120b` is listed with the Models-as-a-Service models.

5. Go to **Gen AI studio** → **Playground**.

6. Click **Create Playground**. Select `qwen25-05b-llmd`. When lab 5.6 is complete, also select `gpt-oss-120b`. When the dialog includes a type, choose **Inference**. Click **Create**.

7. Wait until the chat box is shown. The first playground pulls its image and can take a few minutes.

8. Send this message:

```text
What is OpenShift? Answer in one sentence.
```

?> ✅ The reply is a sentence about OpenShift. The request model is `genai-bff-proxy/qwen25-05b-llmd`. On CPU the answer often takes about a minute. The wording changes between sends. A 400 for `sentence-transformers/ibm-granite/granite-embedding-125m-english` means the embedding model is missing from `registered_resources` in the override.

9. When lab 5.6 is complete, switch the model selector to `gpt-oss-120b`. When the Playground asks for a subscription, choose `gpt-oss-120b-demo`. Send the same message.

?> ✅ The reply is a sentence about OpenShift, usually within a few seconds. A reply of `upstream unreachable` that mentions `x509` means the `https` listener of `maas-default-gateway` still serves the service CA certificate. Return to lab 5.1, step 3.

The next lab registers a tool and opens this same playground.
