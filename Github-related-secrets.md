A secret with the github app secret and client id can be created following these code blocks:
```sh
GH_SECRET=""
GH_CLIENT_ID=""
# If deploying with argo:
APP_NAME="app name used during argo setup"

FN_NAMESPACE=$(argocd app list --port-forward --port-forward-namespace=argocd -o json | jq -r '.[] | select(.metadata.name=="$APP_NAMME$") | .spec.destination.namespace // "default"')

# Or plain helm
FN_NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')
```
Then, create the secret to allow IdP sync
```sh
kubectl create secret generic github-app -n $FN_NAMESPACE --from-literal "GH_SECRET=$GH_SECRET" --from-literal "GH_CLIENT_ID=$GH_CLIENT_ID"
```

#### Example for multiple repository setup
If the tasks definitions are monitored by ArgoCD from `organization1/repository-1`, then a secret must be created with the name `organization1-repository-1`.

```sh
CLIENT_ID="githubAppClientId"
kubectl create secret generic organization1-repository-1 -n fn-controller --from-file key.pem=scripts/key.pem --from-literal "GH_CLIENT_ID=$CLIENT_ID"
```

In the same deployment if the results will be delivered in another github repository, `organization2/repository-results`, a second secret should be created with the name `organization2-repository-results`.
```sh
CLIENT_ID="githubAppClientId"
kubectl create secret generic organization2-repository-results -n fn-controller --from-file key.pem=scripts/key.pem --from-literal "GH_CLIENT_ID=$CLIENT_ID"
