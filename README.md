# KubeYamori

A proposed Go operator for running AI agents inside Kubernetes. Give an agent a workload to watch, a budget and a set of tools. Each investigation leaves a record that an on-call engineer can check.

**Design stage.** This repository contains the [initial system design](docs/initial-system-design.md), example contracts and the [first implementation milestone](docs/first-milestone.md). There is no installable operator, CRD bundle or provider integration yet.

## A rollout stalls

The `checkout` Deployment wants four replicas. Two are available. Kubernetes reports `ProgressDeadlineExceeded`.

1. A platform engineer asks the resident `rollout-watch` agent to investigate.
2. A trusted reader extracts replica counts and rollout conditions. An isolated Job receives only those facts.
3. The agent reports that the rollout has stalled and cites the evidence. It cannot tell whether the cause is an image, a probe or capacity. The operator records that uncertainty.
4. The Job exits. The agent's identity and budget survive. The Deployment stays untouched.

[Follow the example](examples/observe.yaml) · [Inspect the evidence](examples/investigation.json) · [Review the trust boundaries](docs/initial-system-design.md#trust-boundaries)

## What runs where

```mermaid
flowchart TD
    A["OpsAgent · durable identity"] --> R["AgentRun · one investigation"]
    K["Named Deployment"] --> B["Reader · approved fields only"]
    R --> J["Isolated Job · one adapter"]
    B --> J
    J --> F["Validated finding and evidence"]
    F --> H["On-call review"]
```

The operator owns scheduling, permissions and verification. An adapter translates between a typed investigation and an agent runtime. Candidates include Claude Code, Codex, custom agents and a client for a local model. The first adapter will use a deterministic fixture, with no paid calls or provider keys.

**Observe is the default.** The first milestone grants no write access to application workloads. A later, optional executor would require explicit human approval for one bounded action against one resource version. There is no general shell or manifest tool.

## Contributing

Start with the [milestone acceptance tests](docs/first-milestone.md#acceptance-tests) and [contributor guide](CONTRIBUTING.md). Design feedback is particularly useful on how to isolate runners, limit evidence and recover from ambiguous writes.

[Apache License 2.0](LICENSE)
