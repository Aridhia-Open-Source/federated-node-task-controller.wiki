# Task Controller Overview

## What is the Task Controller?

The **Federated Node Task Controller (FNTC)** is a component that enables the FN to operate in **outbound-only mode** — where the cluster makes outbound calls to GitHub rather than accepting inbound API calls from researchers.

Instead of calling the FN API directly, researchers interact with a **GitHub repository**. The Task Controller monitors that repository and, when a new task is submitted and merged, calls the FN API internally from within the cluster, waits for the task to complete, and pushes results back to GitHub.

The Task Controller is a separate open-source project: [github.com/Aridhia-Open-Source/federated-node-task-controller](https://github.com/Aridhia-Open-Source/federated-node-task-controller).

---

## When is the Task Controller used?

There are two common scenarios.

### Federated network deployments (most common)

In a multi-institution federated network — such as PHEMS — the **network operator** typically mandates that all member nodes use outbound mode, regardless of whether individual institutions could technically accept inbound connections.

This is a deliberate design choice: it ensures a consistent, auditable task submission workflow across every node in the network. Researchers submit tasks through a single GitHub-based process, and the network operator can govern what runs across all sites without each institution needing to expose any APIs externally.

If you are joining an existing federated network, check with your network operator whether outbound mode is required — it usually is, and they will provide the GitHub repository details and any network-specific configuration.

### Standalone deployments with connectivity constraints

If you are running a standalone FN and your cluster sits behind a firewall with no inbound ports open, the Task Controller solves this: the cluster only needs outbound HTTPS access to GitHub, not inbound access from anywhere.

### When you don't need it

If you are running a standalone FN where researchers can reach the API directly (e.g. on a shared internal network or with a controlled endpoint), you can skip the Task Controller entirely. Researchers submit tasks via direct API calls and retrieve results the same way.

---

## How it works

```
Researcher           GitHub Repo              Task Controller       Federated Node
    |                     |                         |                     |
    |--creates PR-------->|                         |                     |
    |  (task CRD file)    |                         |                     |
    |                     |<----ArgoCD monitors-----|                     |
    |                     |     applies on merge    |                     |
    |                     |                         |--calls FN API------>|
    |                     |                         |                     |--runs task pod
    |                     |                         |<----polls status--->|
    |                     |<--pushes results--------|                     |
    |<--reviews results---|                         |                     |
    |  (branch: <id>-results)                       |                     |
```

1. A researcher submits a task by opening a PR that adds a task definition file (a Kubernetes Custom Resource, or CRD) to the designated GitHub repository
2. An admin reviews and merges the PR
3. ArgoCD detects the change and applies the CRD to the Kubernetes cluster
4. The Task Controller picks up the CRD and calls the FN API to trigger the task
5. Once complete, results are pushed to the GitHub repository as `results/<task-id>/<task-id>.tar.gz` on a branch named `<task-id>-results`

---

## Key concepts

**GitHub App** — The Task Controller authenticates to GitHub using a GitHub App (similar to a service principal). This lets it read task definitions and push results without relying on personal credentials.

**ArgoCD** — A GitOps tool that watches a branch in your GitHub repository and applies Kubernetes resource changes automatically when PRs are merged. The Task Controller relies on ArgoCD to detect new CRDs.

**CRD (Custom Resource)** — The task definition file a researcher commits to GitHub. It specifies the analytics image to run, and optionally the dataset, environment variables, and output paths.

**`skipUserAuth`** — By default (`controller.skipUserAuth: true`), the controller runs all tasks as its own internal system user rather than verifying the GitHub identity of whoever submitted the CRD. This is simpler but means all tasks share the same identity in audit logs. When `false`, each task is attributed to the individual researcher. In network deployments, your network operator will specify which setting to use.

---

## Deployment

From **FN v1.0.0**, the Task Controller is bundled as a subchart — enable it with `outboundMode: true` in your `values.yaml` and configure it under `fn-task-controller`.

Before FN v1.0.0, it must be installed separately. See the [Task Controller repository](https://github.com/Aridhia-Open-Source/federated-node-task-controller).

---

## Next steps

1. [GitHub Setup](./GitHub-Setup) — create the GitHub App, repository, and pipeline
2. [Deploy](./Deploy) — configure and deploy
3. [Running Tasks](./Running-Tasks) — how researchers submit tasks and retrieve results
