# 🚀 Deploy an OGX server for qwen25-05b-llmd

This lab turns on tool calling for the Module 5 model, creates a database for OGX, and deploys an `OGXServer` that registers `qwen25-05b-llmd`. The last step sends a chat completion through OGX and checks that the answer came from that model.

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

The server uses the `rh-dev` distribution. `VLLM_URL` points at the workload Service from the previous lab, and `INFERENCE_MODEL` is the served name `qwen25-05b-llmd`. `VLLM_TLS_VERIFY` is `false` because that Service presents a cluster-internal certificate.

?> When the protocol column in the previous lab printed `http`, change the `VLLM_URL` scheme in the manifest below from `https` to `http` before you apply it.

1. Create the server:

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
        - name: INFERENCE_MODEL
          value: qwen25-05b-llmd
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

2. Wait for the pod. The first start pulls the OGX image and initializes the database.

```bash
oc get pods -n project01-model-deploy -l app=ogx
oc get pvc -n project01-model-deploy
```

?> ✅ The OGX pod is `1/1` `Running`, and its PVC is `Bound`. A PVC stuck in `Pending` means the project has no StorageClass that can satisfy a 10Gi claim.

```text
NAME                          READY   STATUS    RESTARTS   AGE
qwen-agents-7c9d8b6f5-xxxxx   1/1     Running   0          3m
```

3. Confirm the server finished startup:

```bash
oc logs -n project01-model-deploy -l app=ogx --tail=30 | grep -E 'Uvicorn running|Application startup complete|error|Error'
```

?> ✅ The log contains `Application startup complete` and `Uvicorn running` on port `8321`. A password-authentication error means the Secret and the database role disagree. A connection error to the vLLM host means `VLLM_URL` does not match the workload Service.

4. Read the in-cluster URL the operator published, and expose it with an edge Route:

```bash
oc get ogxserver qwen-agents -n project01-model-deploy -o jsonpath='{.status.serviceURL}{"\n"}'
```

Expected output:

```text
http://qwen-agents-service.project01-model-deploy.svc.cluster.local:8321
```

```bash
OGX_SVC=$(oc get ogxserver qwen-agents -n project01-model-deploy \
  -o jsonpath='{.status.serviceURL}' | sed -E 's#https?://([^./]+).*#\1#')
echo "${OGX_SVC}"

cat << EOF | oc apply -f-
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: qwen-agents
  namespace: project01-model-deploy
spec:
  to:
    kind: Service
    name: ${OGX_SVC}
    weight: 100
  port:
    targetPort: 8321
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
  wildcardPolicy: None
EOF
```

?> ✅ `echo` prints `qwen-agents-service`. The Route hostname is `qwen-agents-project01-model-deploy.apps.<cluster-domain>`.

5. Confirm the Route answers the models API:

```bash
ROUTE=$(oc get route qwen-agents -n project01-model-deploy -o jsonpath='{.spec.host}')
curl -skS --max-time 60 "https://${ROUTE}/v1/models" | jq -r '.data[].id'
```

?> ✅ One of the printed ids contains `qwen25-05b-llmd`. The provider prefix varies (`qwen25-05b-llmd` or `vllm-inference/qwen25-05b-llmd`). An empty list means OGX has not registered the remote model. Read the pod log from step 3 and confirm `VLLM_URL` includes port `8000` and the `/v1` suffix.

## Call the model through OGX

Use the id from the previous step. The request goes to the OGX Route, and OGX forwards it to `qwen25-05b-llmd`.

1. Send a one-sentence question. The CPU model can take up to a minute.

```bash
ROUTE=$(oc get route qwen-agents -n project01-model-deploy -o jsonpath='{.spec.host}')
MODEL_ID=$(curl -skS "https://${ROUTE}/v1/models" | jq -r '.data[].id' | grep 'qwen25-05b-llmd' | head -n 1)
echo "MODEL_ID=${MODEL_ID}"

curl -skS --max-time 180 -X POST "https://${ROUTE}/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg model "${MODEL_ID}" '{
    model: $model,
    messages: [
      {role: "system", content: "You are a helpful assistant."},
      {role: "user", content: "What is OpenShift? Answer in one sentence."}
    ],
    max_tokens: 80,
    temperature: 0.2
  }')" | jq '{model, finish_reason: .choices[0].finish_reason, content: .choices[0].message.content}'
```

?> ✅ `model` contains `qwen25-05b-llmd`, `finish_reason` is `stop` or `length`, and `content` is a sentence about OpenShift. The wording changes between calls.

```text
{
  "model": "vllm-inference/qwen25-05b-llmd",
  "finish_reason": "stop",
  "content": "OpenShift is Red Hat's Kubernetes platform for building, deploying, and running containerized applications."
}
```

The agent lab resolves this same Route and model id again.
