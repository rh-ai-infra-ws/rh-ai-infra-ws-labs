# 📚 MLflow, prompts, and skills

MLflow is the store for the prompt registry and the skills registry. This lab turns on the MLflow Operator, deploys the one shared MLflow server, saves the OpenShift MCP instructions from the previous lab, registers one skill, and saves an agent that calls `gpt-oss-120b` with that prompt and that skill. When lab 5.6 isn't complete, use `qwen25-05b-llmd` wherever this lab names `gpt-oss-120b`.

Use the OpenShift AI dashboard from the previous lab, signed in as the same user, with the project **project01-model-deploy** selected. The MLflow custom resource is cluster-scoped and its name is `mlflow`. The operator runs the server in `redhat-ods-applications`.

The skills registry is a Technology Preview feature.

## Enable the MLflow Operator

Module 1 can already set `mlflowoperator` to `Managed`. Confirm that state before creating the server. An unset or `Removed` value leaves the Prompts and Skills pages without a backend.

1. In the OpenShift console, go to **Ecosystem** → **Installed Operators** → **Red Hat OpenShift AI** → **Data Science Cluster** → `default-dsc` → **YAML**.

2. Under `spec.components`, set the MLflow Operator to `Managed`, then save:

```yaml
spec:
  components:
    mlflowoperator:
      managementState: Managed
```

3. Apply the same change from the CLI:

```bash
oc patch datasciencecluster default-dsc --type=merge -p \
  '{"spec":{"components":{"mlflowoperator":{"managementState":"Managed"}}}}'
```

4. Wait until the DataScienceCluster returns to `Ready`, then confirm the operator pod:

```bash
oc get datasciencecluster default-dsc -o jsonpath='{.status.phase}{"\n"}'
oc get pods -n redhat-ods-applications -o name | grep mlflow-operator
```

?> ✅ The first command prints `Ready`. The second lists a pod such as `pod/mlflow-operator-controller-manager-...`. Reconciliation can sit in `Progressing` for a few minutes. Run the phase command again until it prints `Ready`.

## Deploy the MLflow server

The server uses SQLite for experiment and registry data, and a 10Gi volume for that database and for artifact files. The volume is `ReadWriteOnce`, so the server runs as one replica. Prompts and skill records are stored in this server. The dashboard reads them for the project you have selected.

1. Create the server:

```bash
cat << 'EOF' | oc apply -f -
apiVersion: mlflow.opendatahub.io/v1
kind: MLflow
metadata:
  name: mlflow
spec:
  replicas: 1
  storage:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 10Gi
  backendStoreUri: "sqlite:////mlflow/mlflow.db"
  registryStoreUri: "sqlite:////mlflow/mlflow.db"
  artifactsDestination: "file:///mlflow/artifacts"
  serveArtifacts: true
EOF
```

2. Wait until the server reports `Available` and print its address:

```bash
oc get mlflow mlflow \
  -o jsonpath='Available={.status.conditions[?(@.type=="Available")].status}{"\n"}URL={.status.url}{"\n"}'
oc get pods -n redhat-ods-applications -o name | grep mlflow
```

?> ✅ `Available` is `True`. The pod list includes the operator controller and the MLflow server pod, both running. The first start creates the volume and can take a few minutes. Run the status command again while `Available` is empty or `False`.

?> 📎 `URL` is the MLflow address on the data science gateway, under `/mlflow`. An empty URL with `Available=True` means the gateway route is still being published. The Prompts and Skills pages use the in-cluster service and can load before that URL appears.

## Turn on the prompt registry

Prompt management is on by default. This step writes the flag so a cluster that turned it off shows **Add to prompt registry** and **Gen AI studio** → **Prompts**.

1. In the OpenShift console search bar, enter `OdhDashboardConfig`. Open that kind, select the project **redhat-ods-applications**, open the instance `odh-dashboard-config`, and select the **YAML** tab. Set `promptManagement` to `true`, then save:

```yaml
spec:
  dashboardConfig:
    promptManagement: true
```

2. Apply the same change from the CLI and confirm the flag:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"promptManagement":true}}}'
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.promptManagement}{"\n"}'
```

?> ✅ The command prints `true`.

## Save a prompt

The previous lab left the OpenShift MCP instructions in the Playground **Prompt** tab. Saving them writes a version into the MLflow prompt registry for `project01-model-deploy`.

1. In the OpenShift AI dashboard, select the project **project01-model-deploy**.

2. Go to **Gen AI studio** → **Playground**. Open **Settings** and select the **Prompt** tab.

?> ✅ The box still contains the OpenShift MCP instructions from the previous lab, including `resources_create_or_update`. When the box shows the short default instructions, replace it with that same text before the next step.

3. Click **Add to prompt registry**.

4. In **Save prompt**, set the name to `openshift-mcp-agent`. Set the commit message to `System instructions for the OpenShift MCP server`. Click **Create**.

5. From the left menu, go to **Gen AI studio** → **Prompts** and keep **project01-model-deploy** selected.

?> ✅ `openshift-mcp-agent` is listed. Open it and confirm the text is the OpenShift MCP instructions. A page titled **Admin configuration required** means the `MLflow` object from the previous section is missing or its `Available` condition is still `False`.

6. Return to the Playground **Prompt** tab and load `openshift-mcp-agent`.

?> ✅ The instructions load from the registry into the Prompt box. That load is the check that Gen AI Studio is reading MLflow for this project.

## Share prompts across projects

A global MLflow namespace lets other projects browse prompts that this project saved. The list accepts one namespace. The field sits on `spec`, beside `dashboardConfig`. The operator creates the `mlflow-view` binding after the MLflow server is `Available` and the namespace carries the workspace label.

1. Set the global namespace and label the project:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"globalMLflowNamespaces":["project01-model-deploy"]}}'
oc label namespace project01-model-deploy opendatahub.io/global-mlflow-workspace=mlflow --overwrite
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.globalMLflowNamespaces}{"\n"}'
```

?> ✅ The last command prints `["project01-model-deploy"]`.

2. Wait up to a minute, then confirm the view binding:

```bash
oc get rolebindings -n project01-model-deploy | grep mlflow-view
```

?> ✅ A RoleBinding whose name contains `mlflow-view` is listed. The operator creates it from the groups on the `Auth` resource. An empty result after a minute means the MLflow server is not `Available` yet, or the label is on a different namespace than `globalMLflowNamespaces`.

5. Open **Gen AI studio** → **Playground** → **Settings** → **Prompt**, and choose **Load prompt**.

?> ✅ The prompt library includes `openshift-mcp-agent`. When the dialog has a **Global prompts** tab, that tab lists the same prompt. The dashboard picks up `globalMLflowNamespaces` within a minute. Reload the page when the tab is still empty.

## Turn on the skills registry

The Skills page stays hidden until `skillRegistry` is `true`. The page is **AI hub** → **Skills**, and it uses the same MLflow server as the prompt registry.

1. On `odh-dashboard-config` in **redhat-ods-applications**, set the flag, then save:

```yaml
spec:
  dashboardConfig:
    skillRegistry: true
```

2. Apply the same change from the CLI and confirm the flag:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"skillRegistry":true}}}'
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.skillRegistry}{"\n"}'
```

?> ✅ The command prints `true`.

3. Reload the OpenShift AI dashboard. Open **AI hub** → **Skills** and select **project01-model-deploy**.

?> ✅ The page title is **Skills**, and the description says you can discover and register agent skills for this project. The menu can take a minute to show **Skills**. Reload again when **AI hub** still has only the previous entries. **Admin configuration required** means the MLflow server is not `Available`.

## Register a skill

Register the public `skill-creator` skill by reference. The manifest name in that repository is `skill-creator`. The registry stores the Git source. The skill files stay in the repository.

1. On **AI hub** → **Skills**, click **Create skill**.

2. Select **Import from existing source**. Choose **Git** and enter:

| Field | Value |
| --- | --- |
| URL | `https://github.com/anthropics/skills.git` |
| Ref | `main` |
| Subpath | `skills/skill-creator` |

3. Set the skill name to `@workshop/skill-creator`.

4. Click **Create**.

?> ✅ `@workshop/skill-creator` is listed for `project01-model-deploy`. Open it and confirm the source is the Git URL above and the subpath is `skills/skill-creator`. The form records that reference. A later download of the skill files needs the cluster to reach `github.com`.

## Create the agent

Saving an agent is a Developer Preview feature. The saved agent is a ConfigMap in the project. It records the model and the MLflow prompt, including the prompt version. The skill stays in the skills registry. This section writes the skill name into that prompt version, then saves the agent against the model and the prompt.

1. On `odh-dashboard-config` in **redhat-ods-applications**, set the agent flag, then save:

```yaml
spec:
  dashboardConfig:
    agentConfigManagement: true
```

2. Apply the same change from the CLI and confirm the flag:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"agentConfigManagement":true}}}'
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.agentConfigManagement}{"\n"}'
```

?> ✅ The command prints `true`. Reload the OpenShift AI dashboard. **Save as new agent** appears in the Playground settings panel after the reload.

3. Select the project **project01-model-deploy**. Go to **Gen AI studio** → **Playground**. Open **Settings**.

4. On the **Model** tab, select `gpt-oss-120b` and the subscription `gpt-oss-120b-demo`. The agent creates and changes Deployments, which the previous lab ran on this model.

5. On the **Prompt** tab, load `openshift-mcp-agent` from the prompt registry.

?> ✅ The Prompt tab shows the loaded name `openshift-mcp-agent` and the OpenShift MCP instructions. Load the prompt from the registry when the tab shows only the default text. The agent stores that registry name.

6. On the **MCP** tab, leave **OpenShift-MCP-Server** selected and authorized, as in the previous lab. The prompt tells the model to call that server.

7. Return to the **Prompt** tab. Add this paragraph at the end of the instructions. It is the link from the agent to `@workshop/skill-creator`:

```text
You also follow the skill @workshop/skill-creator from the skills registry. When the user asks to create or improve a skill, write a SKILL.md file. Start it with YAML frontmatter that sets name and description. Use a name of lowercase letters, digits, and hyphens. Put the procedure in the Markdown body.
```

8. Save a new version of `openshift-mcp-agent`. Set the commit message to `Add the skill-creator skill`.

?> ✅ **Gen AI studio** → **Prompts** shows a new version of `openshift-mcp-agent`, and that version contains `@workshop/skill-creator`. The Prompt tab still shows the loaded name `openshift-mcp-agent`.

9. In the settings panel, click **Save as new agent**. When the playground header menu has **Save agent**, that entry opens the same dialog.

10. Set the agent name to `OpenShift assistant`. Set the description to `gpt-oss-120b, prompt openshift-mcp-agent, skill @workshop/skill-creator`. Click **Save**.

?> ✅ The playground header shows **OpenShift assistant**.

11. Go to **Gen AI studio** → **AI asset endpoints** and open the **Agents** tab.

?> ✅ **OpenShift assistant** is listed for `project01-model-deploy`.

12. Read the saved agent. The ConfigMap name starts with `agent-profile-`:

```bash
oc get configmap -n project01-model-deploy -l opendatahub.io/agent-profile=true \
  -o jsonpath='{range .items[*]}{.data.profile\.yaml}{"\n"}{end}'
```

?> ✅ The YAML contains `displayName: OpenShift assistant`, a model block that names `gpt-oss-120b`, and a prompt block whose `name` is `openshift-mcp-agent` and whose `source` is `mlflow`. With the MCP server still selected, the same YAML lists `OpenShift-MCP-Server`. The skill name lives in that prompt version, which you confirmed in step 8.

13. Return to the Playground settings panel and click **Load agent**. Load **OpenShift assistant**.

?> ✅ The header shows **OpenShift assistant**. The **Model** tab is `gpt-oss-120b`, and the **Prompt** tab is `openshift-mcp-agent` with the `@workshop/skill-creator` paragraph. When the Playground asks for a subscription, choose `gpt-oss-120b-demo`. Send: `Which skill do you follow when I ask you to create a skill?` The reply names `skill-creator`. With `qwen25-05b-llmd` the answer often takes about a minute on CPU, and the model sometimes answers without using the prompt text. Send the question again when the reply names a different skill.

## When a registry page stays empty

| What you see | What to check |
| --- | --- |
| `Available` stays `False` | `oc describe mlflow mlflow` and `oc get pvc -n redhat-ods-applications`. A pending volume means the cluster has no default storage class that can bind a 10Gi `ReadWriteOnce` claim. |
| **Prompts** or **Skills** says **Admin configuration required** | `oc get mlflow mlflow` must show `Available=True`. The operator pod must be running in `redhat-ods-applications`. |
| **Add to prompt registry** is missing from the Prompt tab | `spec.dashboardConfig.promptManagement` is `true` on `odh-dashboard-config`. Reload the dashboard. |
| **AI hub** has no **Skills** entry | `spec.dashboardConfig.skillRegistry` is `true`. Reload the dashboard after a minute. |
| **Global prompts** is empty | `spec.globalMLflowNamespaces` is `["project01-model-deploy"]`, the namespace label `opendatahub.io/global-mlflow-workspace=mlflow` is present, and `openshift-mcp-agent` exists under **Gen AI studio** → **Prompts**. |
| **Save as new agent** is missing | `spec.dashboardConfig.agentConfigManagement` is `true`. Reload the dashboard. |
| The saved agent YAML has no `prompt` block | The **Prompt** tab must show the loaded name `openshift-mcp-agent` before **Save as new agent**. Load that prompt from the registry, save the new version, then save the agent again. |

The next lab deploys Gitea and creates a Deployment from a file the agent reads with the Gitea MCP server.
