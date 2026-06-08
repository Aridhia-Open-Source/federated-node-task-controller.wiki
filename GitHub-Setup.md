# GitHub Setup

Before deploying the Task Controller, you need to set up the GitHub side: a GitHub App for authentication, a repository for task definitions, and an Actions pipeline to handle the submission workflow.

This is a one-time setup done by whoever administers the federated node.

---

## 1. Create a GitHub App

The Task Controller uses a GitHub App to authenticate — it lets the controller read task definitions and push results without relying on personal access tokens. Create one App per FN node for maximum auditability.

If you are being instructed to deploy the Federated Node by an existing federated network (e.g. PHEMS) then these credentials may be provided to you by the administrators of that network, in which case you may skip this step.

Follow the [official GitHub documentation](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app). When configuring permissions:

**Repository permissions:**
- Contents: **Read and Write** (to push results; use Read Only if you use separate apps for submitting and receiving)
- Metadata: Read Only (default)
- Pull Requests: **Read and Write**

**Organization permissions:**
- Members: Read Only

After creation you need three things from the App settings page:
- **Client ID** — shown on the App's settings page
- **Private key** — generate and download a `.pem` file from the App page
- **Client Secret** — generate one on the App page

Finally, **install the App** on your organisation or specific repositories. See [GitHub's installation docs](https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app).

> **Tip:** The App's "IP allow list" (at the bottom of the App settings page) lets you restrict which IPs can authenticate with it — useful if you want to lock it down to your cluster's egress IP.

---

## 2. Create the GitHub App Kubernetes secret

The `.pem` private key file must be named `key.pem`. Generate the Kubernetes secret name from your repository name using this snippet:

```bash
python3 -c "import re; repository=input('Enter repo name:\n'); print(re.sub(r'[\W_]+','-', repository.lower()))"
```

For example, `MyOrg/My-Task-Repo` becomes `myorg-my-task-repo`.

Create the secret in the controller namespace:

```sh
CLIENT_ID="your-github-app-client-id"
GH_SECRET="your-github-app-client-secret"

kubectl create secret generic <secret-name> \
    -n fn-controller \
    --from-file key.pem=./key.pem \
    --from-literal "GH_CLIENT_ID=$CLIENT_ID" \
    --from-literal "GH_SECRET=$GH_SECRET"
```

Note the secret name — you'll need it when configuring `idp.github.secret_name` in your values file.

#### Multiple repository setup

If the task definitions repository and the results delivery repository are different GitHub repositories, a separate secret is needed for each. Use the same naming convention (`org-repo`) for each secret name.

```sh
# Secret for task submission repo (ArgoCD-monitored)
kubectl create secret generic organization1-repository-1 \
    -n fn-controller \
    --from-file key.pem=./key.pem \
    --from-literal "GH_CLIENT_ID=$CLIENT_ID" \
    --from-literal "GH_SECRET=$GH_SECRET"

# Secret for results delivery repo (if different)
kubectl create secret generic organization2-repository-results \
    -n fn-controller \
    --from-file key.pem=./key.pem \
    --from-literal "GH_CLIENT_ID=$CLIENT_ID" \
    --from-literal "GH_SECRET=$GH_SECRET"
```

---

## 3. Set up the GitHub repository

If you are joining an existing federated network this repository may already exist, in which case you can jump to Step #4

Create (or designate) a repository where:
- Researchers submit task CRD files via pull requests
- The Task Controller pushes results (this can be the same repo or a different one)

The repository needs at least two branches:
- A **working branch** (e.g. `main`) — where researchers open PRs
- A **monitored branch** (e.g. `argocd`) — what ArgoCD watches; changes here trigger task execution

---

## 3.1. Add the GitHub Actions pipeline (optional)

For convenience we provide an example Github actions pipeline template that can be used to get started with using GitHub as a task orchestrator with the Task Controller.

The pipeline template automatically enriches the CRD with the submitting user's GitHub identity and promotes the file to the ArgoCD-monitored branch. Without it you'd need to manage this manually.

Add this workflow file to your repository (e.g. `.github/workflows/trigger-task.yml`):

```yaml
name: Update Task Definition
run-name: update_crd
on:
  push:
    branches:
      - main   # trigger branch where researchers open PRs

jobs:
  update:
    uses: Aridhia-Open-Source/pipelines/.github/workflows/trigger-task.yml@main
    with:
      DEST_BRANCH: argocd              # branch ArgoCD monitors
      TEMPLATE_PATH: tasks/task.yaml   # path to the CRD file in your repo
    secrets:
      SA_TOKEN: ${{ secrets.SA_TOKEN }} # GitHub App token with write access to DEST_BRANCH
```

The pipeline template is maintained at [Aridhia-Open-Source/pipelines](https://github.com/Aridhia-Open-Source/pipelines/blob/main/.github/workflows/trigger-task.yml). The `SA_TOKEN` secret in the repository should be a GitHub App installation token with write access to the monitored branch.

Feel free to copy the template and modify it as you wish, or use it as a reference for building your own GitHub workflows.

---

## 4. Install and configure ArgoCD

ArgoCD watches the monitored branch and applies CRD changes to the cluster when PRs are merged. If ArgoCD is not already installed in your cluster, see the [Installing ArgoCD](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/wiki/Installing-ArgoCD) wiki page.

Add an ArgoCD Application pointing at your repository's monitored branch and the namespace where the Task Controller is deployed (`fn-controller` by default).

---

## Next step

[Deploy](./Deploy)
