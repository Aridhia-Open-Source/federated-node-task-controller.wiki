## Pre-requisites
In order to have it working, GitHub should be added as an Identity Provider on Keycloak.

Luckily there is an automation in place to take care of this. The only pre-requisite is a secret with the github app secret and client id. It can be created following the template below:
```sh
GH_SECRET=""
GH_CLIENT_ID=""
# If deploying with argo:
FN_NAMESPACE=$(argocd app list --port-forward --port-forward-namespace=argocd -o json | jq -r '.[] | select(.metadata.name=="task-triggers") | .spec.destination.namespace // "default"')
# Or plain helm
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

One more secret to be created is related to the automatic result delivery destination. See [Automatic Result Delivery](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki/Automatic-results-delivery) for the details.

## Deploy

### STANDALONE

Though the helm repo:
```sh
helm repo add fn-task-controller https://aridhia-open-source.github.io/federated-node-task-controller

# Check available releases
helm search repo fn-task-controller --versions

# If you want to check development builds
helm search repo fn-task-controller --devel --versions

# Federated Node namespace
FN_NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')

# Install
helm install fn-task-controller fn-task-controller/fn-task-controller -f <custom_value.yaml> --namespace=$FN_NAMESPACE
```

### AS SUBCHART
When deployed with the Federated Node, only the secret has to be setup.
