# KubeYamori · Initial system design

**Status** · Proposal for review. M1 is the first planned, read-only milestone. All runtime behavior described here is prospective. See the [build plan](first-milestone.md) for what to implement first.

## Decision

An agent lives in a cluster as an `OpsAgent` resource. It has a stable UID, an explicit assignment, a runtime profile and a rolling budget. A Go operator reconciles that identity even when no model is running. An `AgentRun` is one investigation. It receives fresh evidence in an isolated Kubernetes Job, then exits. A new investigation cannot inherit files, credentials or conversations from a previous one.

This keeps idle cost near the cost of the controller and its state. It trades a cold start for isolation and a reproducible record. If startup latency becomes material, measure it before considering warm workers. Durable memory, if introduced, must have a separate owner, provenance, scope and expiration.

**Success for M1** means an engineer can reproduce a stalled-rollout finding in a disposable cluster, interrupt reconciliation and verify that no application was changed and no paid request was made.

## Trust boundaries

```mermaid
flowchart TD
    O["Platform owner"] --> P["Installation policy and runtime catalog"]
    U["On-call engineer"] --> A["OpsAgent and AgentRun"]
    P --> C["Go controller"]
    A --> C
    C -->|Fixed request| B["Evidence reader"]
    B -->|Named GET| K["Application namespace"]
    B -->|Allowed fields| C
    C -->|Create constrained Job| J["Runner namespace · untrusted adapter"]
    J -->|Bounded result| V["Controller validation"]
    V --> R["Run status and audit"]
    V -.->|Later| Q["Typed proposal"]
    Q --> G["Policy and human approval"]
    G --> X["Optional executor"]
    X -->|One conditional scale update| K
```

Each installation serves one trust domain. For the [example](../examples/observe.yaml), the control namespace is `yamori-shop`, the runner namespace is `yamori-shop-runs` and the application namespace is `shop`. Installers prepare all three. No agent can add a namespace or grant a permission. Different tenants receive separate identities, queues, network boundaries and budgets.

| Principal | Minimum intended authority | Explicit restriction |
| --- | --- | --- |
| Platform owner | Set the installation allowlist, runtime image digests, hard limits, admission rules and RoleBindings | No model-supplied policy |
| Agent maintainer | Manage OpsAgents in the control namespace | Cannot expand the installation allowlist |
| On-call engineer | Read agents and findings, create immutable manual runs | Cannot set status, runtime, task text or Job templates on a run |
| Controller | Read and watch both custom resources, update their status and cleanup metadata, maintain its leader Lease, get and update one pre-provisioned quota ConfigMap by name, manage Jobs and read Pod status in the runner namespace | No access to application objects, Secrets, RBAC, exec or token creation |
| Evidence reader | `get` on `apps/deployments` with `resourceNames: [checkout]` in `shop` | No list, watch, logs, Secret access or mutation |
| Runner | Read its supplied request and write one local termination message | No Kubernetes API identity, target access or network in M1 |
| Future executor | `get` and `update` on `apps/deployments/scale` for enrolled names only | Disabled and absent from M1 |

The reader uses a distinct service account and authenticates controller calls over mutually authenticated TLS. It maps an enrolled target key to a fixed API request, uses a direct uncached client and returns only approved fields. It treats the full Deployment response as sensitive. The controller reads runner Pods only in the dedicated runner namespace. Kubernetes RBAC grants access to the whole Pod, so keep its contents limited to the public template and sanitized request. Never use a default cluster-wide informer for these reads.

**Job creation is privileged.** Keep service credentials, trusted services and application Pods out of the runner namespace. Enforce a fixed Job and Pod shape through independent, fail-closed admission, including checks on controller-created Pods. Limit controller updates to approved metadata or status paths. The trusted control plane must be protected separately against principals who could replace it.

Require a pinned image digest and entrypoint, no user PodSpec, no service account token mount or token projection, no Secret or host mounts, no privilege escalation, non-root, dropped capabilities, `RuntimeDefault` seccomp, read-only root filesystem and bounded scratch space. Apply Restricted Pod Security, CPU, memory and storage limits, ResourceQuota and default-deny ingress and egress. Verify the network implementation blocks prohibited paths, including metadata endpoints, before enrollment. Require a stronger sandbox runtime for untrusted third-party code. If controls cannot be demonstrated, refuse that runtime.

## API proposal

Use `yamori.killabayte.github.io/v1alpha1` as the draft group and version. Both M1 resources are namespaced, with the status subresource, `status.observedGeneration` and Kubernetes-style `conditions`. Keep structured reason codes separate from human-readable messages.

### OpsAgent

| Field under `spec` | Contract for M1 |
| --- | --- |
| `mode` | Default and only allowed value `Observe` |
| `runtimeRef` | Required local catalog key. Only `fake-v1` is registered |
| `target` | Required exact `kind: Deployment`, `namespace` and `name`. Match the installation's allowlist and recorded target UID |
| `tools` | Exactly `[ReadRollout]`. No arguments from the model |
| `budget.maxRunsPerHour` | Integer 1–12, counted across a rolling hour |
| `budget.timeoutSeconds` | Integer 10–300, including queue and startup after reservation |
| `budget.maxToolCalls` | Exactly 1 for the evidence read |
| `budget.maxTokens` | Integer 1–8192 for input plus output. The fake consumes zero |
| `suspended` | Default false. True rejects new runs and cancels active ones |

All budget fields are required. Installation ceilings may be lower. Reject requests beyond them. Name fields are valid Kubernetes names and never wildcard patterns. The installation catalog binds an agent slot to one target UID, one approved adapter digest and a policy revision. A recreated target needs fresh enrollment.

Status mirrors readiness, a bounded list of recent reservations keyed by run UID, the active run UID and the last completion time. The authoritative quota record belongs to the installation. The spec cannot supply a URL, credential, prompt, command or raw manifest.

### AgentRun

`spec.agentRef` is a required OpsAgent name in the same control namespace. `spec.trigger` is `Manual` in M1. The entire spec is immutable via a CRD transition rule. One name represents one request. A resubmission with a new name consumes a new reservation.

At first acceptance bind the agent UID and generation, policy revision, runtime digest, target UID and deadline into status. Subsequent reconciles must match those pins. Record the evidence digest and target resource version, runner Job UID, safe evidence summary, finding, usage, timestamps and terminal reason. Use structured conditions such as `Admitted`, `EvidenceReady` and `Completed`. A completed investigation can report an unhealthy workload.

| Phase | Advance when | Failure path |
| --- | --- | --- |
| `Pending` | Policy, readiness and budget pass | `Rejected` with a stable reason |
| `Reserved` | Evidence validated and launch intent persisted | `Failed` on missing, stale or forbidden evidence |
| `Running` | A matching Job succeeds and its output passes validation | `Failed` on malformed output, Job failure or timeout |
| `Completed` | Terminal, with a verified finding | No automatic relaunch |
| `Rejected`, `Failed`, `Cancelled` | Terminal, with reason and timestamps | New work requires a fresh run |

A suspended or deleted agent, changed binding or deleted run cancels nonterminal work. Late results cannot reopen it. The controller never writes model-authored prose into status.

## Reconciliation and recovery

1. Reconcile from persisted state using controller-runtime. Set a cleanup finalizer on a run before launching anything. Reject invalid or suspended references. Pin the accepted configuration on the run with an optimistic status update.
2. Reserve the active slot and budget in one resource-version-conditional update to an installation-owned ConfigMap in the control namespace. This dedicated, pre-provisioned record is keyed by a stable policy slot, independent of agent UID. Among runtime principals, only the controller can update it. It has no agent owner reference. Missing or corrupt records block new reservations. Remove entries older than one hour, count every reservation including failed attempts and cap active work at one. On conflict, re-read. A retry finds its existing UID. Release only the matching active slot after finalization. A sweeper clears abandoned active slots after verifying that their runs and Jobs have ended. Recreating an agent cannot reclaim spent quota. Reassigning or retiring its slot requires draining work and preserving history through the full rolling window.
3. Recheck pins and admission immediately before each external step. Durably mark the single tool call as spent before reading. Save the normalized response before launch. If the read outcome is lost, fail with `EvidenceUnknown` instead of exceeding the call limit.
4. Persist the launch intent. Derive a unique Job name from the run UID. Set `backoffLimit: 0`, `restartPolicy: Never`, parallelism and completions of one, and `activeDeadlineSeconds` to the remaining budget. Use a short termination grace period. Set a durable creation marker once, and issue the create only from the reconcile that wins this update. Recovery of an interrupted create adopts only a matching name, run UID label, image and request digest. Never replace a recorded Job UID that disappeared. A lost create receipt and absent Job require a failed run and operator review.
5. On completion inspect Pods owned by that Job UID. Decode the adapter container's termination message as one bounded JSON value. Accept one valid result. Treat conflicting or ambiguous completions as `AmbiguousResult`. Persist the terminal decision before cleanup. Duplicate reconciles must leave the same decision.
6. Delete the Job with a UID precondition and foreground propagation. Verify cleanup, release the active slot and remove the finalizer. Use a periodic orphan sweep and a long Job TTL as backstops. Keep TTL longer than the run deadline and recovery window. Never use cross-namespace owner references.

Kubernetes can start a Job program more than once. A unique name constrains the Job object, not the number of process starts. M1 makes duplicate work harmless by using a pure fake. Future billable requests require a one-use, durable gateway reservation per logical call. After a lost provider response, count the reserved maximum and stop unless the provider can prove the result without another charge.

## Agent adapter contract

The [sample exchange](../examples/investigation.json) is a test vector containing a request and the expected result. The runner receives only the request, with the real run UID as `runID`. M1 supplies bounded JSON in a fixed environment variable. The adapter writes its result to `/dev/termination-log` with termination message policy `File`. Cap input at 8 KiB and output at 2 KiB. No logs are used as fallback.

```go
// Proposed boundary inside the runner. The controller does not load plugins.
type Adapter interface {
    Run(ctx context.Context, req Request) (Result, error)
}
```

The controller rejects unknown or duplicate keys, wrong protocol or run ID, trailing data, invalid enums, fabricated evidence IDs and inconsistent conclusions. `ReadRollout` allows only generation, observed generation, replica counts and the normalized Progressing condition. Strip labels, annotations, image names, messages, environment, commands and all free text. Treat incoming strings as untrusted data even after filtering.

For `AssessRollout`, reject stale evidence when observed generation differs from generation. A fresh `Progressing=False` with `ProgressDeadlineExceeded` supports `RolloutStalled`. Otherwise report `Inconclusive` in this narrow exercise. `cause` is always `Unknown`. `nextCheck` may be `InspectReadiness` or `None` and grants no permission. The verifier derives the allowed finding from evidence independently.

| Candidate | Integration boundary | Admission requirement |
| --- | --- | --- |
| Deterministic fake | Pure in-process Go function in a pinned Job image | Same request always yields the same typed result |
| Claude Code or Codex | Separate versioned wrappers for supported unattended operation | Prove noninteractive auth, restricted tools, provider routing, metering and data policy for each version |
| Custom agent | An approved image implementing the same exchange | Pass conformance, isolation and output tests |
| Local model | A client behind the internal inference gateway | Enforce the same evidence, deadline, quota and result rules |

No adapter is assumed compatible in advance. Reject a wrapper that needs a general shell, an unrestricted network path, a personal login mount or a credential that bypasses metering. Never mount a developer home or enable ambient plugins.

For remote inference, allow only a mutually authenticated gateway over a dedicated route. A short-lived workload identity binds the run, Pod and permitted action. The gateway holds provider credentials, enforces approved destinations and model IDs, and reserves token and monetary ceilings in a durable transactional ledger before forwarding a call. Charge the installation and tenant across agent recreations, namespace changes and slot rotation. Deny when rates, limits or safe data handling are unknown. Require explicit permission to send sanitized evidence outside the cluster. The default installation permits no external inference.

## Worked incident

```mermaid
sequenceDiagram
    participant H as On-call engineer
    participant C as Controller
    participant B as Reader
    participant J as Runner Job
    H->>C: Create checkout-rollout-001
    C->>C: Bind rollout-watch and reserve one slot
    C->>B: Read enrolled checkout rollout
    B-->>C: Generation 12, 2 of 4 available, deadline exceeded
    C->>J: AssessRollout with evidence e1
    J-->>C: RolloutStalled, cause Unknown, inspect readiness
    C->>C: Validate e1, persist outcome and clean up
    C-->>H: Completed with a finding and zero writes
```

The reader sees desired replicas 4, updated 2 and available 2. Generation and observed generation are both 12. The Progressing condition is false with reason `ProgressDeadlineExceeded`. The report can recommend inspecting readiness. It cannot infer an image pull failure or authorize a rollback. If the reader returns observed generation 11, end with `Failed / StaleEvidence` before launching a Job. If the Job reports an unsupported cause, end with `Failed / InvalidResult` and retain the evidence for review.

## Future changes requiring approval

Introduce two additional namespaced resources only after observe-only operation is proven. `ActionProposal` freezes the run UID, policy revision, evidence hash, target UID, resource version, exact old and new values, verification rule and expiry. `ActionApproval` is a separate, create-only decision tied to the proposal UID and a digest over the canonical action. A trusted approval service records the authenticated reviewer. Never trust a self-declared username. The runner, controller and proposer cannot approve. Denial, revocation, stale policy or expiry closes the proposal.

Begin with a **separate capacity incident** on an opted-in, healthy Deployment. Only `ScaleUpOne` from 3 to 4 replicas within an owner-defined cap is considered. Exclude autoscaled, GitOps-managed, unknown-ownership and unavailable targets. The stalled rollout above remains ineligible.

1. Re-read policy, target, ownership, approval and remaining budget. Require a recent independent saturation signal, matching UID and version, and one unconsumed grant for this exact transition. Stop on uncertainty.
2. Persist an audit receipt and claim the proposal by conditional update. Only the successful claimant may issue a single conditional `/scale` update using the approved resource version and absolute count. Disable automatic write retries. Independent admission limits the executor's identity, target, step size and maximum replicas.
3. A conflict or drift invalidates approval. A lost response or crash after claiming moves the action to `Unknown` for readback and human reconciliation. Seeing four replicas proves the current value only. Never replay a consumed grant.
4. A separate observer checks rollout convergence and service health inside the approved verification window. On regression, freeze new actions and escalate. A compensating scale-down requires fresh evidence and a new approval.

Keep checks close to the write. Cross-resource changes are not atomic. A control-plane failure may delay revocation of an in-flight request. Require fail-closed admission at write time and document the residual race before enabling this feature. A platform kill switch disables new work, revokes gateway grants and blocks executor writes. It cannot undo completed operations.

## Operations and rollout

- **Signals and feedback loops.** M1 accepts only manual requests. Later, normalize alerts by trust domain, target UID and symptom. Persist a deduplication key per incident, suppress self-generated events and require a quiet interval and a fresh signal before reopening. Enforce per-target cooldown, per-tenant concurrency and a cluster-wide spend ceiling. Pause sources on repeated failures.
- **Audit.** Capture run and agent UIDs, policy revision, runtime digest, evidence hash, tool decision, usage, outcome and timestamps. Use Kubernetes audit for authenticated request identity. Status is mutable operational state. Before enabling writes, require a separate append-only audit sink for proposals, reviewers, claims, API responses and verification. Deny writes when it is unavailable. Retain sanitized run summaries for seven days by default, with shorter data lifetimes where required.
- **Observability.** Export Prometheus counters `yamori_runs_total{outcome}`, `yamori_denials_total{reason}` and `yamori_tool_calls_total{tool}`, a run duration histogram and an active-run gauge. Use bounded labels. Correlate by run UID in restricted OpenTelemetry spans for admission, observation, execution and validation. Keep prompts, raw evidence and secrets out of telemetry. Alert on stuck cleanup, gateway budget denials, unknown writes and repeated validation failures.
- **Expansion.** Start with [M1](first-milestone.md), then add event-driven observation and a local inference adapter. Evaluate each hosted wrapper in isolation. Pilot approved actions in one disposable namespace. Expand through explicit namespace enrollment and independent domain policies. Keep RBAC changes, Secrets, node administration, workload execution and arbitrary patches out of the action catalog. Cross-cluster coordination would need a separate design.

## Resident agents beyond M1

Each assignment starts in observation mode. Enroll one domain at a time and keep the evidence readers separate.

| Assignment | Allowed evidence | Suggested outcome |
| --- | --- | --- |
| Capacity | Fixed Prometheus queries for saturation and replica history | Recommend a new limit or a bounded scaling proposal |
| Certificate expiry | Public certificate metadata or expiration metrics, never private keys | Notify the owner before the renewal window closes |
| Release health | Rollout conditions, version identifiers and bounded error-rate comparisons | Flag a regression with a link to the release |
| Version maintenance | Approved component inventory and version policy | Draft a GitOps pull request through a separate repository service, subject to normal code review |

Use one incident record per domain and target UID to link related findings. A coordinator serializes proposals for the same target across agents and holds a durable claim through verification. An unknown write blocks subsequent claims until reconciled. Conflicting recommendations go to the owner. GitOps-managed resources always take the repository path. The maintenance service has no merge authority and agents never receive Git credentials.

## Review questions

- Which sandbox and network controls can an installation actually attest to across upgrades?
- Which adapters can demonstrate complete mediation and bounded spend without personal credentials?
- Which operational signals would justify a production action, and who owns recovery when its result is unknown?

## Kubernetes references

[Job retries and termination](https://kubernetes.io/docs/concepts/workloads/controllers/job/) · [Termination messages](https://kubernetes.io/docs/tasks/debug/debug-application/determine-reason-pod-failure/) · [Deployment progress](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Scale API](https://kubernetes.io/docs/reference/kubernetes-api/apps/deployment-v1/) · [Resource versions](https://kubernetes.io/docs/reference/using-api/api-concepts/) · [Ownership](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/)

[RBAC practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/) · [Named resources](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) · [Service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) · [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) · [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
