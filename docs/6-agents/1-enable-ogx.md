# ⚙️ Enable OGX

This lab confirms that `qwen25-05b-llmd` is still serving, then turns on the OpenShift AI 3.6 components an agent needs: the OGX Operator and the MCP lifecycle operator. Gen AI Studio is the dashboard surface for the same runtime.

## Confirm the model from Module 5

OGX will call the workload Service created for the Module 5 `LLMInferenceService`. Confirm that Service before changing the model.

1. Confirm the inference service is `Ready`:

```bash
oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy
```

Expected output:

```text
NAME              URL                                                                 READY   REASON   AGE
qwen25-05b-llmd   https://maas.apps.<cluster-domain>/project01-model-deploy/qwen25-05b-llmd   True             1d
```

?> ✅ `READY` must be `True`. A value of `False` means the model pod is still starting or has failed. Check `oc get pods -n project01-model-deploy` and return to Module 5 before continuing.

2. Confirm the in-cluster workload Service. The gateway URL in the previous output is the MaaS path. OGX uses the Service that targets the vLLM pods directly:

```bash
oc get svc qwen25-05b-llmd-kserve-workload-svc -n project01-model-deploy \
  -o 'custom-columns=NAME:.metadata.name,PORT:.spec.ports[0].port,PROTOCOL:.spec.ports[0].appProtocol'
```

Expected output:

```text
NAME                                     PORT   PROTOCOL
qwen25-05b-llmd-kserve-workload-svc      8000   https
```

?> 📎 Keep this Service name. The next lab sets `VLLM_URL` to `https://qwen25-05b-llmd-kserve-workload-svc.project01-model-deploy.svc.cluster.local:8000/v1`. The Service speaks HTTPS on port 8000 with a cluster certificate.

3. Make the project visible in the OpenShift AI dashboard:

```bash
oc label namespace project01-model-deploy opendatahub.io/dashboard=true --overwrite
oc get namespace project01-model-deploy -o json | jq -r '.metadata.labels["opendatahub.io/dashboard"]'
```

?> ✅ The second command prints `true`.

## Enable OGX and the MCP lifecycle operator

The OGX Operator installs when `spec.components.ogx.managementState` is `Managed`. The ticketing server in the next labs is an `MCPServer`, which the MCP lifecycle operator reconciles.

1. In the OpenShift console, go to **Ecosystem** → **Installed Operators** → **Red Hat OpenShift AI** → **Data Science Cluster** → `default-dsc` → **YAML**.

2. Set these component states. On a DataScienceCluster v2 object, also set `llamastackoperator` to `Removed`. DataScienceCluster v3 has already dropped that field.

```yaml
spec:
  components:
    ogx:
      managementState: Managed
    mcplifecycleoperator:
      managementState: Managed
    llamastackoperator:
      managementState: Removed
```

3. Apply the same change from the CLI:

```bash
oc patch datasciencecluster default-dsc --type=merge -p \
  '{"spec":{"components":{"ogx":{"managementState":"Managed"},"mcplifecycleoperator":{"managementState":"Managed"}}}}'
```

4. On a v2 DataScienceCluster, remove the Llama Stack Operator. Skip this command when `oc explain` reports that the field is absent:

```bash
if oc explain datasciencecluster.spec.components.llamastackoperator >/dev/null 2>&1; then
  oc patch datasciencecluster default-dsc --type=merge -p \
    '{"spec":{"components":{"llamastackoperator":{"managementState":"Removed"}}}}'
  echo "llamastackoperator set to Removed"
else
  echo "llamastackoperator is not part of this DataScienceCluster version"
fi
```

5. Wait until the DataScienceCluster returns to `Ready`:

```bash
oc get datasciencecluster default-dsc -o jsonpath='{.status.phase}{"\n"}'
```

Expected output:

```text
Ready
```

?> Reconciliation can sit in `Progressing` for a few minutes while the operators roll out. Run the command again until it prints `Ready`.

6. Confirm both operators are running:

```bash
oc get pods -n redhat-ods-applications -l app.kubernetes.io/name=opendatahub-ogx-operator
oc get pods -n redhat-ods-applications -l app.kubernetes.io/name=mcp-lifecycle-operator
oc get crd ogxservers.ogx.io mcpservers.mcp.x-k8s.io
```

?> ✅ Each `oc get pods` lists a pod with `READY` `1/1` and `STATUS` `Running`. The CRD list includes `ogxservers.ogx.io` and `mcpservers.mcp.x-k8s.io`.

```text
NAME                                  READY   STATUS    RESTARTS   AGE
opendatahub-ogx-operator-756b547b99-x82hc   1/1     Running   0          19h

NAME                                          READY   STATUS    RESTARTS   AGE
mcp-lifecycle-operator-6b8c7d5f4-xxxxx        1/1     Running   0          2m

NAME                      CREATED AT
ogxservers.ogx.io         2026-12-17T20:54:44Z
mcpservers.mcp.x-k8s.io   2026-12-18T16:33:32Z
```

## Confirm Gen AI Studio

Gen AI Studio is enabled by default in OpenShift AI 3.6. The Playground entry is shown when the OGX Operator is installed. Confirm the dashboard flag before the agent lab opens the playground.

1. Read the flag:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o json | jq -r '.spec.dashboardConfig.genAiStudio // "unset"'
```

?> ✅ `true` or `unset` both leave Gen AI Studio on. The default for an unset flag is `true`.

2. When the command prints `false`, turn the feature on:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"genAiStudio":true}}}'
```

3. In the OpenShift AI dashboard, confirm the left navigation contains **Gen AI studio**. The **Playground** item is listed under it.

?> The dashboard pod picks up `OdhDashboardConfig` within a minute. Reload the page when the menu is still the previous one.
