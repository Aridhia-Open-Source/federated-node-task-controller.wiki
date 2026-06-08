# Deploy

This guide assumes you have:

- A working Federated Node (verified with [Post-Deploy Testing](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/wiki/Post-Deploy-Testing))
- Completed [GitHub Setup](./GitHub-Setup)


## How deployment works

From FN v1.0.0, the Task Controller is bundled as a subchart in the Federated Node Helm chart. You enable and configure it in your existing `values.yaml` - no separate `helm install` is needed.

The controller runs in its own namespace (`fn-controller` by default) and communicates with the FN backend over the cluster's internal network - it never needs an inbound connection from outside.

On first deployment, the chart automatically creates an internal system user (`controller@fn.com`) in Keycloak that the controller uses to authenticate its API calls to the FN backend. You don't need to create this user manually.


## 1. Enable outbound mode

Add to your `values.yaml`:

```yaml
outboundMode: true
```


## 2. Configure the Task Controller

All Task Controller settings go under `fn-task-controller` in your `values.yaml`.

### Minimal example (local storage, GitHub delivery)

```yaml
outboundMode: true

fn-task-controller:
  storage:
    size: 100Mi
    local:
      path: /data/controller

  idp:
    github:
      secret_name: myorg-my-task-repo     # secret created in GitHub Setup step 2
      secret_key: GH_SECRET               # key in that secret for the client secret
      clientid_key: GH_CLIENT_ID          # key in that secret for the client ID
      orgAndRepo: MyOrg/My-Task-Repo      # repo researchers submit tasks from

  delivery:
    github:
      repository: MyOrg/My-Task-Repo     # repo where results are pushed (can be same)
```

### Azure storage example

Use a YAML anchor to share the storage config between the FN and the controller:

```yaml
outboundMode: true

storage: &storage
  azure:
    secretName: fn-azure-storage
    shareName: files

fn-task-controller:
  storage: *storage

  idp:
    github:
      secret_name: myorg-my-task-repo
      secret_key: GH_SECRET
      clientid_key: GH_CLIENT_ID
      orgAndRepo: MyOrg/My-Task-Repo

  delivery:
    github:
      repository: MyOrg/My-Results-Repo
```

### Delivering results to a non-GitHub destination

Results can be pushed to any endpoint that accepts Bearer token, Basic auth, or AzCopy authentication. First create a secret with the auth token, and label it with the destination hostname:

```sh
kubectl create secret generic my-delivery-secret \
    -n fn-controller \
    --from-literal="auth=<bearer-token-or-azcopy-url>"

kubectl label secret my-delivery-secret \
    -n fn-controller \
    "url=your-destination.example.com"
```

Then in `values.yaml`:

```yaml
fn-task-controller:
  delivery:
    other:
      url: your-destination.example.com   # hostname only, no http:// prefix
      auth_type: Bearer                   # or AzCopy, or Basic
```


## 3. Understanding `skipUserAuth`

The `controller.skipUserAuth` setting (default: `true`) controls whether the Task Controller verifies the GitHub identity of whoever submitted a task CRD.

- **`true` (default):** All tasks run as the internal `controller@fn.com` system user. Simpler setup, but all tasks share the same identity in audit logs.
- **`false`:** The controller verifies the submitting GitHub user against Keycloak before triggering the task. This requires `idp.github` to be configured and the GitHub App to be set up with the `orgAndRepo` field. Each task is attributed to the individual researcher in audit logs.

For most deployments, `true` is fine. Set it to `false` if you need per-researcher audit attribution.


## 4. Ensure the dataset and user exist on the FN

Before the controller can trigger tasks on behalf of researchers, the target dataset must exist in the FN. If you're using `skipUserAuth: true` the controller's system user already has admin access - just ensure the dataset is registered.

Get an admin token:

```sh
TOKEN=$(curl --silent --location "$FN_HOST/login" \
    --header "Content-Type: application/x-www-form-urlencoded" \
    --data-urlencode "username=admin@your-institution.com" \
    --data-urlencode "password=$PASSWORD" | jq -r '.token')
```

Register the dataset if not already done:

```sh
curl --location "$FN_HOST/datasets/" \
    --header 'Content-Type: application/json' \
    --header "Authorization: Bearer $TOKEN" \
    --data '{
        "name": "my-dataset",
        "host": "db.your-institution.example.com",
        "port": 5432,
        "username": "db_user",
        "password": "db_password",
        "type": "postgres",
        "repository": "MyOrg/My-Task-Repo"
    }'
```

Linking `repository` to the dataset means any CRD submitted from that GitHub repo will automatically associate with this dataset - no need to specify the dataset ID in every CRD.


## 5. Apply the updated values

```sh
helm upgrade federatednode federated-node/federated-node \
    -f values.yaml \
    --namespace federated-node
```


## 6. Verify the controller is running

```sh
kubectl get pods -n fn-controller
```

The `analytics-operator` pod should reach `Running`. Check its logs:

```sh
kubectl logs -n fn-controller deployment/analytics-operator
```

You should see the controller start up and begin watching for CRDs. If it can't reach the FN backend, check that the `fn-controller` namespace can reach `http://backend.<fn-namespace>.svc.cluster.local:5000`.


## Values reference

| Path | Field | Description | Default |
|---|---|---|---|
| `installCRDs` | | Install CRDs | `true` |
| `controller` | `tag` | Docker image tag | Chart `appVersion` |
| `controller` | `skipUserAuth` | Skip GitHub identity verification | `true` |
| `controller` | `vol_path` | Internal volume mount path | - |
| `namespaces` | `controller` | Namespace for controller pods | `fn-controller` |
| `namespaces` | `keycloak` | Keycloak namespace (must match FN) | `keycloak` |
| `namespaces` | `tasks` | Tasks namespace (must match FN) | `tasks` |
| `storage` | `capacity` | Persistent storage allocation | `1Gi` |
| `storage` | `mountOptions` | List of mount options passed to the storage volume | `[]` |
| `storage.azure` | `secretName` | Azure Storage Account secret name | - |
| `storage.azure` | `shareName` | Azure file share name | - |
| `storage.azure` | `provisioner` | Override the Azure storage class provisioner | `disk.csi.azure.com` |
| `storage.nfs` | `url` | NFS server hostname or IP | - |
| `storage.nfs` | `path` | NFS export path | - |
| `storage.local` | `path` | Host path for controller data | - |
| `idp.github` | `secret_name` | Secret containing GitHub App credentials | - |
| `idp.github` | `secret_key` | Key in secret for the client secret | - |
| `idp.github` | `clientid_key` | Key in secret for the client ID | - |
| `idp.github` | `orgAndRepo` | GitHub `org/repo` researchers submit from | - |
| `delivery.github` | `repository` | GitHub `org/repo` where results are pushed | - |
| `delivery.other` | `url` | Alternative delivery hostname (no `http://`) | - |
| `delivery.other` | `auth_type` | Auth type: `Bearer`, `AzCopy`, or `Basic` | - |


## Next step

[Running Tasks](./Running-Tasks)
