# Contributing to KubeYamori

Start with one incident, the exact evidence needed and the outcome an operator should be able to verify. Use synthetic data. Keep credentials, private cluster records, full logs and provider transcripts out of issues and pull requests.

For a design change, update the [design](docs/initial-system-design.md), [examples](examples/) and [acceptance tests](docs/first-milestone.md#acceptance-tests) together. Describe the minimum new permission, how a denial looks, and what happens if the controller dies after each side effect. Keep future capabilities separate from the current milestone.

For implementation, open a small pull request against one milestone test. Include reproducible checks and observed results. Reviewers should reproduce one failure case as well as the happy path. Use a disposable test cluster without production credentials. Report anything you could not verify.

## Optional AI-assisted workflow

[Kurama](https://github.com/killabayte/kurama) can coordinate development in a separate, trusted worktree. Follow its setup and budget guidance. Keep the factory, private run state and approval keys outside this repository. A good first task is linked in the [M1 brief](docs/first-milestone.md#first-pull-request).

Gather evidence with Shinobi, have Shogun propose and review a plan, obtain a maintainer decision, then let Niten implement and review the approved scope. Have Kagami check the result against the original request independently. Verify the accepted snapshot before merging. Record the checks that actually ran. A human contributor can follow the same review process.

Approval of an engineering plan has no effect on a running cluster. The operator has no dependency on the development factory.
