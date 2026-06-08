# Running Tasks

This guide is for **researchers** submitting tasks through GitHub, and for **administrators** monitoring execution.

---

## Before you start

Confirm with your FN administrator that:

- The analytics image you want to run is in a registry registered with the FN
- The GitHub repository is set up and ArgoCD is monitoring it (see [GitHub Setup](./GitHub-Setup))
- If `skipUserAuth: false` — your GitHub account is linked to an FN user with dataset access

---

## The task definition (CRD)

A task is submitted as a YAML file committed to the designated GitHub repository. The file defines a Kubernetes Custom Resource of kind `Analytics`.

### Minimal CRD (v1.8.0+)

```yaml
apiVersion: tasks.federatednode.com/v1
kind: Analytics
metadata:
  name: my-analysis-jan-2025
spec:
  image: ghcr.io/your-org/your-analysis-image:1.0
```

The `source` and `user` fields are added automatically by the GitHub Actions pipeline when the PR is merged — you don't include them.

### CRD with optional fields

```yaml
apiVersion: tasks.federatednode.com/v1
kind: Analytics
metadata:
  name: my-analysis-jan-2025
spec:
  image: ghcr.io/your-org/your-analysis-image:1.0

  # Target dataset — if the repository is already linked to a dataset
  # via the 'repository' field on the dataset, this can be omitted
  dataset:
    id: 1
    name: my-dataset

  # Additional environment variables passed to your container
  env:
    MY_PARAM: "value"
    ANOTHER_PARAM: "42"

  # Pre-fetch data from the dataset DB before the container runs
  db_query:
    query: "SELECT * FROM patients WHERE cohort = 'A'"
    dialect: postgres

  # Map output paths inside the container to named result folders
  outputs:
    figures: /app/output/figures
    tables: /app/output/tables
```

### v1.7.0 and older

```yaml
apiVersion: tasks.federatednode.com/v1
kind: Analytics
metadata:
  name: my-analysis-jan-2025
spec:
  image: ghcr.io/your-org/your-analysis-image:1.0
  project: project-name
```

---

## Submitting a task

1. **Create or update the CRD file** in your local clone of the task repository

2. **Open a pull request** targeting the working branch (e.g. `main`)

3. **Get the PR reviewed and merged** — your FN administrator or a designated reviewer approves the PR

4. The GitHub Actions pipeline (if configured) enriches the CRD with your GitHub identity and commits it to the ArgoCD-monitored branch

5. **ArgoCD detects the change** and applies the CRD to the Kubernetes cluster

6. **The Task Controller picks it up** and triggers the task. You can follow progress in the controller logs:

```sh
kubectl logs -n fn-controller deployment/analytics-operator -f
```

---

## Retrieving results

Once the task completes, the Task Controller pushes results to the configured results repository. Look for a new branch named `<task-id>-results` with results at:

```
results/<task-id>/<task-id>.tar.gz
```

Download and extract:

```sh
tar -xzf <task-id>.tar.gz
```

### If Task Review is enabled

If your FN has [Task Review](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/wiki/Task-Review) enabled, results will be held until an administrator approves them. There is no automatic notification — coordinate with your administrator.

---

## For administrators: monitoring execution

**Controller logs:**
```sh
kubectl logs -n fn-controller deployment/analytics-operator -f
```

**Task status via API:**
```sh
curl "$FN_HOST/tasks/" \
    --header "Authorization: Bearer $TOKEN" | jq .
```

**Analytics pod logs:**
```sh
kubectl get pods -n tasks
kubectl logs -n tasks <pod-name>
```

**CRD annotation state** — the controller uses annotations on the CRD to track lifecycle. Useful for debugging:
```sh
kubectl get analytics -A
kubectl describe analytics <crd-name>
```

Lifecycle annotations the controller manages:

| Annotation | Meaning |
|---|---|
| `tasks.federatednode.com/user: ok` | GitHub identity verified (only when `skipUserAuth: false`) |
| `tasks.federatednode.com/task_id: <id>` | Task has been triggered, ID recorded |
| `tasks.federatednode.com/done: true` | Task pod has completed |
| `tasks.federatednode.com/results: true` | Results fetched and delivered |
| `tasks.federatednode.com/tries: <1-5>` | Retry count — controller retries failed steps up to 5 times with exponential backoff |

---

## Troubleshooting

**CRD applied but no task appears in the FN**
- Check controller logs for authentication errors
- Confirm the dataset exists and its `repository` field matches the GitHub repo, or that `dataset.id` is set in the CRD
- Confirm the registry containing the image is registered with the FN

**Task appears in the FN but no pod is created**
- Check the image is from a registered registry (`GET /registries/`)
- If `enable_image_whitelist: true`, check the image is on the allowlist (`GET /containers`)
- Check backend logs: `kubectl logs -n federated-node deployment/backend`

**Results not pushed to GitHub**
- Check the controller has the correct GitHub App credentials
- Confirm the App is installed on the results repository with Contents: Write permission
- Check controller logs for delivery errors — the controller retries up to 5 times with exponential backoff before giving up

**`tries` annotation keeps incrementing**
- The controller is hitting errors and retrying. Describe the CRD for the full annotation history and cross-reference with controller logs to find the failure reason
