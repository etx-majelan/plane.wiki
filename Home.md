This is majelanX's fork of [Plane Community Edition](https://github.com/makeplane/plane). It is not affiliated with Plane Software, Inc., and keeps Plane's AGPL-3.0 license.

The fork adds epics, initiatives, work item types and its own GitHub integration, plus smaller changes for running Plane on Kubernetes and AWS.

## Documentation

The documentation lives in the repository, next to the code it describes, so a change and its documentation go through the same pull request:

- [Overview](https://github.com/etx-majelan/plane/blob/main/docs/fork/README.md): what the fork adds, how to work on it, how it follows upstream and how releases are built.
- [GitHub integration](https://github.com/etx-majelan/plane/blob/main/docs/fork/github-integration.md): how branches, pull requests and deployments link to and move work items, and how to set it up.
- [Patches to upstream files](https://github.com/etx-majelan/plane/blob/main/docs/fork/upstream-patches.md): every change to Plane's own code, and why.
- [API contract](https://github.com/etx-majelan/plane/blob/main/docs/fork/api-contract.md): the endpoints and payloads the official Python SDK and MCP server expect.

majelanX team members find how we use Plane (the work item workflow, our GitHub integration setup, deployment) in the [plane-infrastructure wiki](https://github.com/etx-majelan/plane-infrastructure/wiki), which only the organization can read.
