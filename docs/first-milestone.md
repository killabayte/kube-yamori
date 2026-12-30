# M1 · Investigate one stalled rollout

**Planned deliverable** · In a disposable cluster, create the two [example resources](../examples/observe.yaml) and get one verified `RolloutStalled` finding. Reconciliation survives a leader restart. The application receives zero writes. No paid inference or external network access is needed.

This brief describes future work. It contains no installation instructions for the current design-only repository.

## First pull request

Implement the deterministic evidence contract in a small Go module at `github.com/killabayte/kube-yamori`. Use the standard library for this slice. Start from the [sample exchange](../examples/investigation.json) and the [adapter rules](initial-system-design.md#agent-adapter-contract).

- Define typed request, evidence and result structs with explicit JSON tags. Parse the two halves of the fixture independently. Use a strict decoder with duplicate-key and size checks.
- Implement a fake adapter and a separate verifier. Run them in a unit test with an injected context and a table of valid, stale, oversized and malicious inputs. Do not let the verifier call the fake to decide correctness.
- The intended checks for this first PR are `go test ./...`, `go test -race ./...` and `go vet ./...`. No Kubernetes client, network call, provider SDK or cluster should be needed to exercise the contract.

## Build order

| Slice | Go packages or assets to introduce | Exit evidence |
| --- | --- | --- |
| 1 · Contract | `internal/protocol`, `internal/adapter/fake`, `internal/verify` | Positive fixture and negative tests above |
| 2 · Resource API | `api/v1alpha1`, generated manifests under `config/crd` | Both YAML documents round-trip against a real test API server. Defaults, enum restrictions and immutability are enforced |
| 3 · Reconciliation | `cmd/manager`, `internal/controller`, `internal/policy` | controller-runtime integration tests with an injected clock, reader and Job client prove reservation and recovery |
| 4 · Isolation | `cmd/reader`, `cmd/runner`, `config/rbac`, `config/policy` | Actual restricted Job and separate reader in a disposable kind cluster with policy enforcement |
| 5 · Acceptance | `test/e2e` and operator runbook | Repeatable incident, fault injection, audit evidence and cleanup checks |

For slice 2, scaffold with Kubebuilder and use structural schemas, validation markers and status subresources. Use `metav1.TypeMeta` and `metav1.ObjectMeta` on both resources. Define corresponding list types, register them in the scheme and generate deep copies. Suggested Go field mapping follows.

| Go type | Fields | API contract |
| --- | --- | --- |
| `OpsAgentSpec` | `Mode Mode`, `RuntimeRef string`, `Target TargetRef`, `Tools []Tool`, `Budget Budget`, `Suspended bool` | Exact lower-camel JSON names in the sample |
| `TargetRef` | `Kind string`, `Namespace string`, `Name string` | A single enrolled Deployment |
| `Budget` | `MaxRunsPerHour int32`, `TimeoutSeconds int32`, `MaxToolCalls int32`, `MaxTokens int32` | [M1 limits](initial-system-design.md#opsagent) |
| `AgentRunSpec` | `AgentRef string`, `Trigger Trigger` | Same-namespace lookup, immutable after creation |
| `OpsAgentStatus` | Observed generation, conditions, active run UID, recent reservations and last completion time | Mirror up to 12 entries from the installation quota record |
| `AgentRunStatus` | Phase, observed generation, conditions, binding, deadline, receipts, evidence summary, result and usage | [Transitions and pins](initial-system-design.md#agentrun) |

Use `envtest` for CRD validation and controller state transitions. Test the actual Job controller, admission restrictions, network behavior, owner references and cleanup in kind with an enforcing CNI. Include a live denial probe, since creating a NetworkPolicy object alone cannot establish isolation.

## Acceptance tests

| Exercise | Required result |
| --- | --- |
| Induce a controlled rollout stall using a failing readiness probe after a healthy baseline | Fresh deadline-exceeded condition yields `Completed / RolloutStalled`. The cause remains `Unknown`. Compare workload spec and API audit writes before and after the investigation |
| Leave the Deployment controller one generation behind in the reader fixture | `Failed / StaleEvidence`. Zero Jobs launched |
| Use an unlisted target, rename a target by recreation or request a new tool | Admission or policy rejection before accessing that target or starting a Job |
| Race two runs and restart the leader after the first reservation | At most one active slot per agent. Only one reservation per run UID. The other run is rejected as busy |
| Restart after Job creation and before recording its UID | Adopt the exact matching Job. Treat a mismatched Job as a collision and never delete it |
| Submit a fifth request during the example's rolling hour | Quota denial even after controller restart. A failed run still counts |
| Delete and recreate the agent after four runs, then remove the quota record in a test | Recreated agent remains capped. Missing quota state blocks new work. Only a drained active slot is reusable. Historical reservations expire after one hour |
| Deliver a duplicate completion, invented evidence ID, unknown cause or oversized message | No duplicate accepted finding. Invalid or ambiguous outputs fail closed |
| Try a privileged Job, a token mount and egress to API, DNS, metadata and internet endpoints | Admission rejects forbidden shapes. Network probes cannot reach forbidden destinations |
| Suspend or delete the agent mid-run, then deliver a late result | Cancel work, remove runner resources, release the active slot and ignore the result |
| Stop the reader, exceed the deadline or interrupt cleanup | Explicit failure reason, bounded retries for cleanup and no extra model or tool calls |

A reviewer should retain sanitized test output, observed RoleBinding permissions, API audit counts and the final run status. A passing design review alone cannot satisfy M1.
