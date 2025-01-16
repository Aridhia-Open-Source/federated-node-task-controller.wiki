## Deploy
In order to have it working, GitHub should be added as an Identity Provider on Keycloak.

Luckily there is an automation in place to take care of this. The only pre-requisite is a secret with the github app secret and client id. It can be created following the template below:
```sh
GH_SECRET=""
GH_CLIENT_ID=""
kubectl create secret generic github-app -n fn-controller --from-literal "GH_SECRET=$GH_SECRET" --from-literal "GH_CLIENT_ID=$GH_CLIENT_ID"
```
Just make sure the `fn-controller` namespace matches the one in your values file under `namespaces.controller`.
If none is specified `fn-controller` is the default value.

Once the secret has been created set in the values file as follows:
```yaml
idp:
  github:
    secret_name: github-app
    secret_key: GH_SECRET
    clientid_key: GH_CLIENT_ID
```
Of course, use the secret name and key names used in the bash command above.

Then deploy as follows:

__note__ set the `namespace_name` environment variable to match the namespace name where the Federated Node has been deployed on. That's needed to automatically look for secrets/configmaps
```bash
cd k8s/fn-task-controller
helm install fncontroller . -f dev.values.yaml -n $namespace_name
```
or though the helm repo:
```sh
# Stable version
helm repo add fn-task-controller https://gitlab.com/api/v4/projects/aridhia%2Ffederated-node/packages/helm/stable
# Dev version
helm repo add fn-task-controller https://gitlab.com/api/v4/projects/aridhia%2Ffederated-node/packages/helm/develop

# Install
helm install fn-task-controller fn-task-controller/fn-task-controller -f <custom_value.yaml> --create-namespace --namespace=$namespace_name
```