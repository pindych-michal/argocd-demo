# OpenShift Lightspeed 2.0 – Low Level Design

Dec 7, 2026 · @Michal Pindych

## 1. Scope, assumptions and versions

This design describes a reusable deployment of Red Hat OpenShift Lightspeed 2.0 that can be installed on any supported OpenShift cluster. One Operator delivers two components: the **intelligent assistant** backed by (tested with **OpenAI)**, and **autonomous agents** (tested with **Anthropic API)**. All manifests can be applied with `oc` or with any GitOps tool.

| Item | Value |
| --- | --- |
| Product | Red Hat OpenShift Lightspeed Operator 2.0.x, channel `stable` |
| Assistant support level | GA (cluster interaction and BYO Knowledge are Technology Preview) |
| Agent support level | Technology Preview, not supported for production SLAs |
| Minimum OpenShift | 4.16 for the assistant; 5.0 for autonomous agents |
| Architecture | x86\_64 |
| Assistant LLM | OpenAI API (`type: openai`), tool-calling model |
| Agent LLM | Anthropic API (`type: Anthropic`), Claude model |
| Delivery | OLM `Subscription`; configuration as Kubernetes manifests (`oc apply` or GitOps) |
| Namespace | `openshift-lightspeed` (fixed by the product) for all components and Secrets |

Assumptions:

- The cluster can reach `api.openai.com` and `api.anthropic.com` over HTTPS, directly or through the cluster-wide proxy.
- The cluster has a valid OpenShift subscription (OpenShift Container Platform, Kubernetes Engine, Virtualization Engine or Platform Plus).

Placeholders used in this document: `<openai_model>`, `<claude_model>`, `<group>`, `<run>`, `<target-namespace>`, `<registry>/<org>/<image>`.

## 2. Architecture

The assistant and the agent share one Operator, one namespace and the OpenShift MCP server, but have **separate configuration APIs, separate LLM provider definitions and separate identities**. Neither reuses the other's provider or Secret.

&#91;embedded content: component architecture · assistant and agent paths\]

Both paths reach the cluster through the Kubernetes API: the assistant through the MCP server with the user's token, the agent from sandbox pods with service accounts.

| Aspect | Intelligent assistant | Autonomous agents |
| --- | --- | --- |
| Purpose | Interactive Q&A and guided changes in the web console | Alert- or request-driven diagnosis and remediation workflows |
| Config API | `ols.openshift.io/v1alpha1` `OLSConfig` (name `cluster`) | `agentic.openshift.io/v1alpha1` `LLMProvider`, `Agent`, `ApprovalPolicy`, `AgenticRun`, `AgenticOLSConfig` |
| LLM provider | OpenAI (`spec.llm.providers[].type: openai`) | Anthropic (`LLMProvider.spec.type: Anthropic`) |
| Secret key | `apitoken` | `ANTHROPIC_API_KEY` |
| Runtime | `lightspeed-app-server` pod (DeepAgents runtime) | Ephemeral sandbox pods, one per workflow step |
| Cluster identity | Logged-in user's token (Kubernetes passthrough) | Service accounts `lightspeed-agent` (read) and per-run sandbox SA (write) |
| Change control | Per tool call approval in the chat (`toolsApprovalConfig`) | Per workflow stage approval (`ApprovalPolicy`) |
| Knowledge | RAG over OpenShift docs (RHOKP), BYO Knowledge | Skills (OCI images with runbooks), `oc`/`kubectl` in sandbox |
| User interface | Lightspeed chat panel; REST API `/v1/` | **Agentic Runs** console page; `oc agentic` CLI plugin |

### Workloads in `openshift-lightspeed`

| Deployment | Component | Role |
| --- | --- | --- |
| `lightspeed-operator-controller-manager` | Shared | Reconciles `OLSConfig`, deploys assistant workloads |
| `lightspeed-agentic-operator-controller-manager` | Agent | Reconciles agentic CRs, creates sandboxes and per-run RBAC |
| `lightspeed-app-server` | Assistant | Lightspeed service API (port 8443), RHOKP sidecar for docs RAG |
| `lightspeed-postgres-server` | Assistant | Conversation history, quota data |
| `lightspeed-console-plugin` | Assistant | Chat panel in the web console |
| `openshift-mcp-server` | Shared | Cluster introspection tools (read and write), blocks Secrets and RBAC objects |
| `lightspeed-agentic-console-plugin` | Agent | **Agentic Runs** pages |
| `lightspeed-agentic-alerts-adapter` | Agent | Polls Alertmanager, creates `AgenticRun` objects |
| `lightspeed-otel-collector` | Shared | Log and trace collection |

### Agent resource chain

`AgenticRun` (namespaced, one per workflow) → `Agent` (cluster-scoped; model, limits, per-step instructions) → `LLMProvider` (cluster-scoped; provider type, endpoint, Secret). An `Agent` named `default` must exist. `ApprovalPolicy` `cluster` gates the stages; the optional `AgenticOLSConfig` `cluster` only carries the global `spec.suspended` switch.

### AgenticRun stages

&#91;embedded content: AgenticRun lifecycle · 4 stages, 4 terminal states\]

Analysis, Verification and Escalation run automatically; Execution waits until an administrator picks an option or denies the run.

1. **Analysis** (required): read-only investigation; produces root cause, risk assessment and ranked remediation options marked reversible or irreversible. Status becomes **Proposed**.
2. **Execution** (optional): applies the selected option in a sandbox with a per-run Role.
3. **Verification** (optional): checks that the triggering condition is resolved. Success → **Completed**.
4. **Escalation**: runs only after a failed execution or verification; summarizes for a human. Status **Escalated**.

Other terminal states: **Failed** and **Denied**. A run that defines only `analysis` ends at **Completed** after Analysis and never offers an Approve action.

## 3. Prerequisites and sizing

Plan for about 1.5 CPU and 6 GiB of memory for the assistant stack, plus a 75 GiB ephemeral-storage request for the documentation sidecar on one node.

| Component | Min CPU | Min memory | Max memory | Other |
| --- | --- | --- | --- | --- |
| Application server | 0.5 | 1 GB | 4 Gi | — |
| PostgreSQL | 0.3 | 300 Mi | 2 Gi | 1 GiB PVC when `spec.ols.storage` is set |
| Console plugin | 0.1 | 50 Mi | 100 Mi | — |
| Operator | 0.1 | 64 Mi | 256 Mi | — |
| RHOKP docs sidecar | 2 (default request) | 2 GiB | — | 75 GiB ephemeral storage; tune via `spec.ols.deployment.rhokp` |
| Agent sandboxes | per run | per run | — | Short-lived pods, up to `maxConcurrentRuns` in parallel |

Other prerequisites:

- `cluster-admin` for installation; if a GitOps tool delivers the manifests, its service account needs rights to create cluster-scoped RBAC and custom resources.
- Egress (or `spec.ols.proxyConfig`) to `https://api.openai.com/v1` and `https://api.anthropic.com`. Agent sandboxes are separate pods: behind a TLS-inspecting proxy they must also trust the proxy CA.
- OpenAI and Anthropic API keys with enough quota; tool calling enabled on both models. Tool calling noticeably increases token usage.
- At least one non-admin identity-provider user, so that RBAC enforcement can be tested (kubeadmin always has assistant access).
- Cluster telemetry status known: with telemetry on, Lightspeed transcripts and feedback go to Red Hat Insights unless disabled in `OLSConfig`.

## 4. Operator installation

The Operator is installed through OLM with three objects; everything else in this design is plain Kubernetes manifests that can be applied in order with `oc apply` or synchronised by a GitOps tool.

### 4.1 OLM objects

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-lightspeed
  labels:
    openshift.io/cluster-monitoring: "true"
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-lightspeed
  namespace: openshift-lightspeed
spec:
  targetNamespaces:
    - openshift-lightspeed
  upgradeStrategy: Default
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: lightspeed-operator
  namespace: openshift-lightspeed
spec:
  channel: stable
  name: lightspeed-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic     # Manual if upgrades must be scheduled
```

Only one `OperatorGroup` may exist in the namespace; remove any group left by an earlier installation from the console.

### 4.2 Apply order

| Order | Objects | Depends on |
| --- | --- | --- |
| 1 | `Namespace`, `OperatorGroup`, `Subscription` | — |
| 2 | Agent RBAC (`ClusterRole`, `ClusterRoleBinding`) | Namespace |
| 3 | Secrets with provider API keys (out of band) | Namespace |
| 4 | `OLSConfig` `cluster` | CSV `Succeeded` (CRD registered), OpenAI Secret |
| 5 | `LLMProvider`, then `Agent` `default`, then `ApprovalPolicy` `cluster` | CSV `Succeeded`, Anthropic Secret |

```bash
oc wait --for=jsonpath='{.status.phase}'=Succeeded csv -n openshift-lightspeed \
  -l operators.coreos.com/lightspeed-operator.openshift-lightspeed --timeout=300s
oc get deploy -n openshift-lightspeed
```

## 5. Intelligent assistant design (OpenAI)

The assistant is defined by one Secret and one `OLSConfig`. Cluster access runs under the requesting user's token, and every non-read tool call waits for approval in the chat.

### 5.1 Credentials (manual, outside Git)

The Secret key is always `apitoken`, regardless of provider.

```bash
read -s OPENAI_API_KEY
oc create secret generic openai-api-key -n openshift-lightspeed \
  --from-literal=apitoken="$OPENAI_API_KEY"
unset OPENAI_API_KEY
```

### 5.2 OLSConfig

```yaml
apiVersion: ols.openshift.io/v1alpha1
kind: OLSConfig
metadata:
  name: cluster                      # mandatory name, cluster-scoped
spec:
  llm:
    providers:
      - name: openai
        type: openai
        url: https://api.openai.com/v1
        credentialsSecretRef:
          name: openai-api-key
        models:
          - name: <openai_model>     # tool-calling model
  ols:
    defaultProvider: openai
    defaultModel: <openai_model>
    introspectionEnabled: true       # default; OpenShift MCP server
    userDataCollection:
      feedbackDisabled: true
      transcriptsDisabled: true
    guardrails:
      toolResultInspection:
        enabled: true                # default
    # rag:                           # optional, see 5.6
    #   - image: <registry>/<org>/<image>:latest
  toolsApprovalConfig:
    approvalType: tool_annotations   # default
    approvalTimeout: 600
```

The docs list `toolsApprovalConfig` under `spec`; confirm with `oc explain olsconfig.spec` on the target version.

### 5.3 Key settings

| Setting | Field | Value in this design | Notes |
| --- | --- | --- | --- |
| Cluster interaction | `spec.ols.introspectionEnabled` | `true` (default) | Requires tool calling; Tech Preview |
| Tool approval | `spec.toolsApprovalConfig.approvalType` | `tool_annotations` | Read tools run; write tools need approval. Alternatives: `always`, `never` |
| Approval timeout | `spec.toolsApprovalConfig.approvalTimeout` | `600` s | Minimum 1 |
| Tool-result inspection | `spec.ols.guardrails.toolResultInspection.enabled` | `true` | Classifier runs on the same provider and counts against quota |
| Data to Red Hat | `spec.ols.userDataCollection` | both disabled | Cluster-wide telemetry opt-out also stops it |
| Docs RAG | `spec.ols.byokRAGOnly` | `false` | RHOKP sidecar indexes OCP docs for the cluster version |
| Query redaction | `spec.ols.queryFilters` | none | Does not apply to MCP tool output or RAG content |
| Proxy / CA | `spec.ols.proxyConfig`, `additionalCAConfigMapRef` | not set | Needed only behind a TLS-inspecting proxy |

### 5.4 Access control

- Chat access is binary: only users bound to `lightspeed-operator-query-access` (plus kubeadmin) can submit questions.
- MCP calls use Kubernetes passthrough: the user's bearer token is validated with `TokenReview` and forwarded, so the assistant can read or change only what the user's own RBAC allows.
- The built-in MCP server blocks Secrets and RBAC objects.

```bash
oc adm policy add-cluster-role-to-group lightspeed-operator-query-access <group>
```

### 5.5 Interfaces

- Web console chat panel (Lightspeed icon); alerting rules and silences can be attached to a prompt.
- REST API `/v1/` on service `lightspeed-app-server:8443` (ClusterIP); expose with a `reencrypt` Route if external access is needed. Gradio UI `/ui` is for debugging only.

### 5.6 Custom documentation (BYO Knowledge)

Your own documentation can be added to the assistant's RAG: Markdown files are packaged by a Red Hat tool into a container image, the image is pushed to a registry, and `OLSConfig` lists it in `spec.ols.rag`. The assistant then searches it alongside the OpenShift documentation and cites your pages. BYO Knowledge is Technology Preview and applies to the assistant only; the agent uses skills instead.

&#91;embedded content: BYO Knowledge pipeline · docs to RAG image to assistant\]

A new image pushed under the same tag reaches the assistant without any change to `OLSConfig`.

**Input rules**

- Only Markdown (`.md`) is accepted. Convert AsciiDoc, HTML, Confluence exports or PDFs first (for example with `pandoc`). A whole documentation repository can be used: point the tool at its directory tree.
- Add front matter so answers show a proper title and a clickable link; without it the first `#` heading becomes the title and the file path the URL.

**Build and publish the image**

```bash
podman login registry.redhat.io

podman run -it --rm --device=/dev/fuse \
  -v $XDG_RUNTIME_DIR/containers/auth.json:/run/user/0/containers/auth.json:Z \
  -v <docs_dir>:/markdown:Z \
  -v <output_dir>:/output:Z \
  registry.redhat.io/openshift-lightspeed-tech-preview/lightspeed-rag-tool-rhel9:latest

podman load < <output_dir>/<image>.tar
podman tag localhost/<image>:latest <registry>/<org>/<image>:latest
podman push <registry>/<org>/<image>:latest
```

**Attach it to the assistant**

```yaml
spec:
  ols:
    rag:
      - image: <registry>/<org>/<image>:latest   # several images allowed
    imagePullSecrets:                           # only for private registries
      - name: <pull_secret>
    byokRAGOnly: false                          # true = answer only from BYO images, no RHOKP
```

| Behaviour | Detail |
| --- | --- |
| Updates | Images with a floating tag (`latest`) are tracked through `ImageStream`s; the cluster checks for a new image about every 15 minutes and reloads the RAG database |
| Automation | A CI pipeline in the documentation repository can rebuild and push the image on every change; no `OLSConfig` change is needed |
| Pull secrets | `spec.ols.imagePullSecrets` is a list tried in order for every BYO image |
| Data exposure | Retrieved chunks are sent to the LLM provider with the prompt; do not include secrets |
| Trust | BYO content is not inspected for prompt injection; restrict who can change the source repository and the image |

Verify by asking a question that only your documentation answers; the response should cite your title and URL.

## 6. Autonomous agent design (Anthropic)

The agent analyses automatically and changes the cluster only after a human approves the Execution stage. All runs are created in `openshift-lightspeed`; the target namespace is named in the request text.

### 6.1 RBAC

| Object | Subject | Grants | Why |
| --- | --- | --- | --- |
| `ClusterRoleBinding` `lightspeed-agent-cluster-reader` | SA `openshift-lightspeed/lightspeed-agent` | `cluster-reader` | Analysis and verification read access |
| `ClusterRoleBinding` `lightspeed-agent-monitoring-view` | same | `cluster-monitoring-view` | Prometheus and Alertmanager data |
| `ClusterRole` `agentic-operator-escalation` + binding | SA `lightspeed-agentic-operator-controller-manager` | full verbs on `""`, `apps`, `batch`, `networking.k8s.io` | The Operator creates a per-run Role for the execution sandbox and can only grant what it holds |

Operator v2.0.0 does **not** create the reader bindings; without them every run fails with `no ClusterRoleBinding found with subject openshift-lightspeed/lightspeed-agent`. The analysis LLM proposes the per-run RBAC, so execution can need other API groups (`route.openshift.io`, `monitoring.coreos.com`). Red Hat states that for Tech Preview `cluster-admin` on the Operator SA is the only reliable option; this design keeps the scoped role and extends it per failure.

### 6.2 Credentials (manual, outside Git)

```bash
read -s ANTHROPIC_API_KEY
oc create secret generic anthropic-api-key -n openshift-lightspeed \
  --from-literal=ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY"
unset ANTHROPIC_API_KEY
```

### 6.3 LLMProvider and Agent

```yaml
apiVersion: agentic.openshift.io/v1alpha1
kind: LLMProvider
metadata:
  name: anthropic
spec:
  type: Anthropic                    # Anthropic | OpenAI | GoogleCloudVertex | AWSBedrock | AzureOpenAI
  anthropic:                         # block must match spec.type
    credentialsSecret:
      name: anthropic-api-key
    # url: <override>                # only for a proxy or Anthropic-compatible endpoint
---
apiVersion: agentic.openshift.io/v1alpha1
kind: Agent
metadata:
  name: default                      # required fallback agent
spec:
  llmProvider:
    name: anthropic
  model: <claude_model>              # model ID from the Anthropic console
  maxTurns: 200                      # 1-500 tool-use turns per step
  timeouts:
    analysisSeconds: 600
    executionSeconds: 600
    verificationSeconds: 1800
    escalationSeconds: 600
```

Optional `Agent` fields: `reasoningConfig` (Claude: `thinking`, `budget_tokens`) and `instructions` per step, which replace the built-in step prompts. Extra agents (for example `fast`, `smart`) can share the same `LLMProvider` with different models.

### 6.4 ApprovalPolicy

```yaml
apiVersion: agentic.openshift.io/v1alpha1
kind: ApprovalPolicy
metadata:
  name: cluster
spec:
  maxConcurrentRuns: 5
  stages:
    - name: Analysis
      approval: Automatic
    - name: Execution
      approval: Manual
    - name: Verification
      approval: Automatic
    - name: Escalation
      approval: Automatic
```

| Stage | Setting | Effect |
| --- | --- | --- |
| Analysis | Automatic | Read-only diagnosis starts immediately |
| Execution | Manual | Nothing changes until an admin approves an option |
| Verification | Automatic | Result checked right after execution |
| Escalation | Automatic | Human summary produced immediately after a failure |

Without an `ApprovalPolicy` every stage is manual. The policy is cluster-wide; it cannot differ per alert.

### 6.5 AgenticRun usage

`oc agentic run create` and the console create **analysis-only** runs (only `spec.analysis`). A run that should remediate must be created from a manifest that also lists `execution` and `verification`:

```yaml
apiVersion: agentic.openshift.io/v1alpha1
kind: AgenticRun
metadata:
  name: <run>
  namespace: openshift-lightspeed    # must be this namespace
spec:
  request: |
    Deployment <app> in namespace <target-namespace> is crash looping.
    Find the root cause and fix it. Change only resources in <target-namespace>.
  analysis:
    agent: default
  execution:
    agent: default
  verification:
    agent: default
```

Other `spec` fields: `analysisOutput.mode` (`Default`, `Minimal`), `revisionFeedback`, `targetCluster`, `terminalTTL`, `tools` (extra MCP servers, `requiredSecrets`, skills). Completed runs are kept 14 days (`status.deleteAfter`).

```bash
oc agentic run watch <run> -n openshift-lightspeed
oc agentic run approve <run> -n openshift-lightspeed --stage=execution --option=0 --wait
oc agentic run deny <run> -n openshift-lightspeed --stage=execution
oc agentic run logs <run> -n openshift-lightspeed --step execution
```

Stage names in the CLI are lowercase; `--option` is a 0-based index matching the order of options in the console.

### 6.6 Alert-driven triggering (optional)

The `lightspeed-agentic-alerts-adapter` polls Alertmanager and creates runs for alerts routed to receivers listed in ConfigMap `alerts-adapter-config`. The ConfigMap is linked through `spec.ols.deployment.alertsAdapter.configMapRef` in `OLSConfig`.

| Key | Default | Purpose |
| --- | --- | --- |
| `filtering.allowedReceivers` | none (adapter idle) | Alertmanager receiver names whose alerts are investigated |
| `preRunDelay` | `0s` | Minimum firing time before a run starts |
| `postRunDelay` | `1h` | Wait before re-investigating the same alert |
| `deduplication.ignoredLabels` | `pod`, `instance`, `endpoint`, `uid` | Labels ignored when matching duplicate alerts |
| `agent.default` / `agent.<step>` | `default` | Agent per workflow step |
| `tools.skills` | — | OCI skill images and paths, used in analysis only |

## 7. Security and data handling

Prompts, cluster context and tool output leave the cluster only towards the configured LLM provider; Red Hat infrastructure is not in that path. Telemetry to Red Hat is a separate, disabled channel in this design.

### 7.1 Data flow and trust boundary

&#91;embedded content: trust boundary · what leaves the cluster\]

Requests carry the prompt, cluster context, RAG chunks and tool results; telemetry to Red Hat is a separate channel, disabled in this design.

| Stays in the cluster | Crosses to OpenAI / Anthropic | Crosses to Red Hat |
| --- | --- | --- |
| Authentication, RBAC checks, RAG retrieval, human approval, tool execution, tool-result inspection, audit logs, sandbox logs (Postgres `templogs`) | User prompt, added cluster context, RAG snippets, tool results; for the agent: resource metadata, alerts, events, diagnostic output collected with `oc` | Only with telemetry on: transcripts (every 2 h) and feedback via Insights. Disabled here by `userDataCollection` |

Use of the agent is subject to the LLM provider's acceptable use policy. Red Hat does not use prompts or responses to train models.

### 7.3 Prompt injection

The default system prompt tells the model to treat tool results as data, and a classifier inspects every tool result before the model sees it. On detection or classifier error the operation stops and returns a fixed message; for the agent the whole `AgenticRun` is marked Failed.

Known gaps: user prompts, conversation history, RAG content, attachments and skills are not inspected. Replacing the system prompt with `querySystemPrompt` removes the default guardrails. Treat BYO Knowledge and skill images as trusted content.

### 7.4 Audit logging

- On by default (`spec.audit.enabled: true`); structured JSON always goes to stdout, OTel spans only when `spec.audit.otel.endpoint` is set.
- Every event carries `trace_id` (conversation ID for the assistant, `AgenticRun` UID for the agent), `user_id`, `timestamp`, `component`.
- Approval events record the approver (`approver.username`, injected by a mutating webhook) whether approval came from the console, CLI or API.
- Key agent events: `agenticrun.received`, `sandbox.rbac.created`, `agenticrun.approval.completed`, `agenticrun.execution.completed`, `agenticrun.terminal`.
- `AgenticRun` objects expire after 14 days; forward pod logs or OTel data to the central log store for longer retention.

### 7.5 Residual risks

- Agent execution runs under broad service-account permissions, not the approver's identity.
- The LLM proposes the RBAC for its own execution sandbox.
- Remediation proposals can be wrong; there is no automatic rollback of an interrupted execution.

## 8. Operations

### 8.1 Post-deployment verification

```bash
oc get deploy -n openshift-lightspeed
oc get olsconfig cluster
oc get llmprovider anthropic; oc get agent default; oc get approvalpolicy cluster
oc logs deploy/lightspeed-app-server -c lightspeed-service-api -n openshift-lightspeed | grep Uvicorn
oc agentic run create -n openshift-lightspeed --request "Is this OpenShift cluster healthy?"
oc agentic run list -n openshift-lightspeed
```

The `Agent` CR has no status condition; only a successful `AgenticRun` proves the Anthropic connection.

### 8.2 Day-2 tasks

| Task | Procedure |
| --- | --- |
| Rotate OpenAI key | `oc create secret generic openai-api-key ... --dry-run=client -o yaml \| oc apply -f -`; the Operator restarts the service |
| Rotate Anthropic key | Same pattern for `anthropic-api-key`; new sandboxes pick it up |
| Change model | Edit `OLSConfig` models/defaultModel or `Agent.spec.model` in Git |
| Stop all agent activity | `oc agentic suspend --yes`; check with `oc agentic status`; `oc agentic resume` |
| Clean up runs | `oc agentic run delete <name>`; otherwise removed after 14 days |
| Grant chat access | Add the group to `lightspeed-operator-query-access` |
| Upgrade | Automatic install-plan approval on channel `stable`; read release notes first, agent features are Tech Preview |

## 9. Troubleshooting

The console shows little more than a status, so diagnose from the CLI: the `AgenticRun` status conditions, namespace events and Operator logs explain almost every failure.

### 9.1 Diagnostic commands

```bash
NS=openshift-lightspeed

# General
oc get csv,deploy,pods -n $NS
oc get events -n $NS --sort-by=.lastTimestamp | tail -30

# Assistant
oc get olsconfig cluster -o yaml | yq '.status'
oc logs deploy/lightspeed-operator-controller-manager -n $NS --tail=200
oc logs deploy/lightspeed-app-server -c lightspeed-service-api -n $NS --tail=200

# Agent
oc get agenticrun -A
oc get agenticrun <run> -n $NS -o yaml | yq '.status'          # conditions: reason + message
oc agentic run logs <run> -n $NS --step analysis
oc logs deploy/lightspeed-agentic-operator-controller-manager -n $NS --tail=300 | grep -iE 'error|<run>'
oc get pods -n $NS -w                                          # sandbox pods are short-lived
oc get events -A -w --field-selector type=Warning              # watch while creating a run

# Egress test to Anthropic (401/404 = network and TLS work)
oc run net-test -n $NS --rm -it --restart=Never --image=registry.access.redhat.com/ubi9/ubi -- \
  curl -sS -o /dev/null -w '%{http_code}\n' https://api.anthropic.com/v1/models
```

### 9.2 Assistant

| Symptom | Cause | Fix |
| --- | --- | --- |
| No pods after creating `OLSConfig` | Secret `openai-api-key` missing or key not named `apitoken` | Create the Secret; the Operator retries on its own |
| `OLSConfig` fails to apply (no kind OLSConfig) | CRD not registered yet | Wait for retry; CSV must be `Succeeded` |
| Answers without documentation links | RHOKP sidecar still indexing (first start, upgrades) | Wait; check `lightspeed-app-server` pod readiness and ephemeral storage |
| Assistant does not see live resources | `introspectionEnabled: false` or model without tool calling | Enable; use a tool-calling model |
| User cannot submit questions | Missing `lightspeed-operator-query-access` | Bind the user or group |
| "Lightspeed stopped the operation because a tool result failed the safety inspection" | Classifier false positive on large output (known issue 2.0) or classifier request rejected by provider | Ask a narrower question; check logs for `inspection.outcome=classifier_error`; test with `toolResultInspection.enabled: false` in Git |
| HTTP 401/429 from provider in service logs | Invalid key, quota or rate limit | Rotate key; raise provider limits |
| TLS errors to `api.openai.com` | TLS-inspecting proxy | Set `proxyConfig` and `additionalCAConfigMapRef` |
| Write action never executes | Approval card not answered within `approvalTimeout` | Approve within 600 s |

### 9.3 Agent

| Symptom | Cause | Fix |
| --- | --- | --- |
| Every run fails at once: `no ClusterRoleBinding found with subject openshift-lightspeed/lightspeed-agent` | Reader RBAC missing | Apply 6.1 bindings |
| Run Failed in \~2 s, reason `SandboxFailed`, "The container could not be located when the pod was terminated" | Run created outside `openshift-lightspeed`; sandbox cannot read the Anthropic Secret (also image pull or SCC errors) | Create runs in `openshift-lightspeed`; read the pod Warning events |
| Completed with options, no Approve button | Analysis-only run (no `execution` in spec): CLI and console default | Create the run from a manifest with `execution` and `verification` |
| `invalid argument "A" for "--option"` | `--option` is a 0-based integer | `--option=0` |
| Execution fails with `forbidden` or `attempting to grant RBAC permissions not currently held` | Execution role lacks an API group | Add the group to `agentic-operator-escalation`; non-production only: `cluster-admin` |
| Provider error 401 / `authentication_error` | Wrong key or Secret key not `ANTHROPIC_API_KEY` | `oc get secret anthropic-api-key -n $NS -o jsonpath='{.data}' \| jq keys` |
| Provider error 404 / `not_found_error` | Model ID not available to the key | Fix `Agent.spec.model` |
| Provider error 429 or credit balance | Rate limit or exhausted credits | Raise limits; lower `maxConcurrentRuns` |
| `LLMProvider` rejected | Per-provider block does not match `spec.type` | `type: Anthropic` needs the `anthropic:` block |
| Run waits forever before Analysis | No `ApprovalPolicy` | Apply the policy or approve the stage |
| Run fails with `ToolResultSafetyInspectionFailed` | Tool-result classifier rejected output | See assistant row; setting is passed to sandboxes via ConfigMap `lightspeed-agentic-configuration` |
| No runs from alerts | Adapter has no `allowedReceivers` or receiver name differs from Alertmanager | Match receiver names from `alertmanager-main` Secret |
| Interrupted execution left partial changes | No automatic rollback | Read `--step execution` logs, revert manually, then rerun |
| Fix applied but reverted minutes later | GitOps self-heal on the remediated workload | Apply the fix in Git instead |

## 10. Limitations and sources

### 10.1 Known limitations

- Autonomous agents, cluster interaction and BYO Knowledge are Technology Preview; Red Hat does not recommend them for production.
- Agents require OpenShift 5.0 and x86\_64.
- `oc agentic run create` (plugin) has no flags for execution or verification steps.
- Verification confirms the alert condition cleared, not the root cause; there is no post-run monitoring or automatic rollback.
- Direct remediation on GitOps-managed workloads is reverted by the GitOps tool; the agent cannot open a pull request.
- Tool-result classifier can reject large outputs (known issue in 2.0).
- Results depend on the model; Red Hat publishes evaluation results but does not support or recommend specific models.

### 10.2 Sources

Red Hat OpenShift Lightspeed 2.0 documentation:

- [About: Evaluate OpenShift Lightspeed capabilities](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/about/ols-about-openshift-lightspeed)
- [Release notes 2.0 and 2.0.1](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/release_notes/ols-release-notes)
- [Installing OpenShift Lightspeed](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/install/ols-installing-lightspeed)
- [Configuring and deploying OpenShift Lightspeed](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/configure/ols-configuring-openshift-lightspeed)
- [Configure and deploy autonomous agents](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/configure/ols-configuring-deploying-agentic-lightspeed)
- [OLSConfig API reference](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/configure/olsconfig-api)
- [Audit logging and tracing](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/configure/ols-configuring-audit-logging-tracing)
- [Autonomous troubleshooting](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/configure/ols-autonomous-agentic-troubleshooting)
- [Glossary](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/2.0/html/glossary/ols-glossary)
