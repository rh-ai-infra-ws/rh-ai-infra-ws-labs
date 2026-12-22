# 🚀 Deploy an OGX server for qwen25-05b-llmd

This lab turns on tool calling for the Module 5 model, creates a database for OGX, and deploys an `OGXServer` that registers `qwen25-05b-llmd`. The last step opens the Playground in the OpenShift AI dashboard and checks that the model answers.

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

The `rh` image registers every name it discovers from vLLM under the provider `vllm-inference`. vLLM on this `LLMInferenceService` advertises two names: `qwen25-05b-llmd` and `publishers/project01-model-deploy/models/qwen25-05b-llmd`. The Playground then calls OGX with `genai-bff-proxy/` added in front of those ids, and OGX returns 404 because it never registered that string.

The Playground also creates a vector store with the embedding model `sentence-transformers/ibm-granite/granite-embedding-125m-english`. The image does not register that model, so the create returns 400.

This lab overrides the image config. The chat provider id is `genai-bff-proxy`, and `allowed_models` keeps only `qwen25-05b-llmd`, so the id the Playground sends is `genai-bff-proxy/qwen25-05b-llmd`. The same file registers the granite embedding model and a local FAISS store for the vector-store call. `VLLM_URL` points at the workload Service from the previous lab. `VLLM_TLS_VERIFY` is `false` because that Service presents a cluster-internal certificate.

The OpenShift router is outside this project. The server's network policy allows pods in `project01-model-deploy` and `redhat-ods-applications`. The manifest adds the ingress router so the Route in the next lab can reach port 8321.

?> When the protocol column in the previous lab printed `http`, change the `VLLM_URL` scheme in the server manifest below from `https` to `http` before you apply it.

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
      provider_type: remote::vllm
      config:
        base_url: ${env.VLLM_URL}
        max_tokens: ${env.VLLM_MAX_TOKENS:=2048}
        api_token: ${env.VLLM_API_TOKEN:=fake}
        tls_verify: ${env.VLLM_TLS_VERIFY:=false}
        refresh_models: false
        allowed_models:
          - qwen25-05b-llmd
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

2. Create the server. `overrideConfig` mounts the ConfigMap. The ingress rule is the router; the operator keeps the rules for this project, for `redhat-ods-applications`, and for monitoring.

```bash
cat << 'EOF' | oc apply -f-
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
        - name: VLLM_URL
          value: https://qwen25-05b-llmd-kserve-workload-svc.project01-model-deploy.svc.cluster.local:8000/v1
        - name: VLLM_TLS_VERIFY
          value: "false"
        - name: VLLM_MAX_TOKENS
          value: "2048"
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

3. Wait for the pod. The first start pulls the OGX image and initializes the database.

```bash
oc get pods -n project01-model-deploy -l app=ogx
oc get pvc -n project01-model-deploy
```

?> ✅ The OGX pod is `1/1` `Running`, and its PVC is `Bound`. A PVC stuck in `Pending` means the project has no StorageClass that can satisfy a 10Gi claim.

```text
NAME                          READY   STATUS    RESTARTS   AGE
qwen-agents-7c9d8b6f5-xxxxx   1/1     Running   0          3m
```

4. Confirm the server finished startup:

```bash
oc logs -n project01-model-deploy -l app=ogx --tail=30 | grep -E 'Uvicorn running|Application startup complete|error|Error'
```

?> ✅ The log contains `Application startup complete` and `Uvicorn running` on port `8321`. A password-authentication error means the Secret and the database role disagree. A connection error to the vLLM host means `VLLM_URL` does not match the workload Service.

5. Read the in-cluster URL the operator published:

```bash
oc get ogxserver qwen-agents -n project01-model-deploy -o jsonpath='{.status.serviceURL}{"\n"}'
```

Expected output:

```text
http://qwen-agents-service.project01-model-deploy.svc.cluster.local:8321
```

?> ✅ The host is `qwen-agents-service` and the port is `8321`.

6. List the model ids from inside the pod. The Route is created in the next lab.

```bash
oc exec -n project01-model-deploy deploy/qwen-agents -- \
  python -c 'import json,urllib.request; data=json.load(urllib.request.urlopen("http://127.0.0.1:8321/v1/models", timeout=30)); print("\n".join(m["id"] for m in data["data"]))'
```

?> ✅ The list includes `genai-bff-proxy/qwen25-05b-llmd` and `sentence-transformers/ibm-granite/granite-embedding-125m-english`. A missing chat id means `VLLM_URL` does not include port `8000` and the `/v1` suffix, or `allowed_models` does not name `qwen25-05b-llmd`. An id that starts with `vllm-inference/` means the pod is still running the image default config. Confirm `overrideConfig` on the `OGXServer` and that the ConfigMap has the label `ogx.io/watch=true`.

## Test the model in the Playground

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
CLUSTER_DOMAIN=$(oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}')
echo "https://data-science-gateway.${CLUSTER_DOMAIN}"
```

3. Open that address in a browser. Log in with the same OpenShift user, and select the project **project01-model-deploy**.

4. Go to **Gen AI studio** → **AI asset endpoints** and open the **Models** tab.

?> ✅ `qwen25-05b-llmd` is listed. An empty Models tab means the label from step 1 is missing, or the inference service is not `Ready`.

5. Go to **Gen AI studio** → **Playground**.

6. Click **Create Playground**. Select `qwen25-05b-llmd`. When the dialog includes a type, choose **Inference**. Click **Create**.

7. Wait until the chat box is shown. The first playground pulls its image and can take a few minutes.

8. Send this message:

```text
What is OpenShift? Answer in one sentence.
```

?> ✅ The reply is a sentence about OpenShift. The request model is `genai-bff-proxy/qwen25-05b-llmd`. On CPU the answer often takes about a minute. The wording changes between sends. A 404 for `genai-bff-proxy/vllm-inference/publishers/project01-model-deploy/models/qwen25-05b-llmd` means that gateway name is still in the model list from the previous section. A 400 for `sentence-transformers/ibm-granite/granite-embedding-125m-english` means that embedding id is missing from the same list.

The next lab registers a tool and opens this same playground.
