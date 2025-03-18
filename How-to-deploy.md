## Deploy
In order to have it working, GitHub should be added as an Identity Provider on Keycloak.

Luckily there is an automation in place to take care of this. The only pre-requisite is a secret with the github app secret and client id. It can be created following the template below:
```sh
GH_SECRET=""
GH_CLIENT_ID=""
FN_NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')

kubectl create secret generic github-app -n $FN_NAMESPACE --from-literal "GH_SECRET=$GH_SECRET" --from-literal "GH_CLIENT_ID=$GH_CLIENT_ID"
```
By creating it in the federated node namespace, the controller will be able to "copy" it to the appropriate namespace. This is done to avoid conflicts with the controller namespace creation, as helm deems it as unusable due to missing ownership annotations/labels.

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
helm repo add fn-task-controller https://aridhia-open-source.github.io/federated-node-task-controller


# Install
helm install fn-task-controller fn-task-controller/fn-task-controller -f <custom_value.yaml> --create-namespace --namespace=$namespace_name
```