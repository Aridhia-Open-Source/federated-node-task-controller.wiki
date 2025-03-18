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
One more secret (if applicable) to create is related to the additional result delivery destination that is not github.

Create a secret with whichever name you prefer, and then add the label with the url it should be used on.

To make it as broad as possible, the url should not include `http://` or `https://`. Basically the hostname.
```sh
secret_name="super-secret"
url=""
token=""

kubectl create secret generic -n fn-controller "${secret_name}" --from-literal="auth=${token}"

kubectl label secret "${secret_name}" -n fn-controller "url=${url}"
```


Then deploy as follows:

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

## Usage
There are 2 things to setup:
- ArgoCD monitoring the repository/branch where the CRD is stored (and subjected to the PR-pipeline process)
- Let the controller know where to find credentials details for the target on where to push the results.

One example can be a GitHub repository:

A github apps private key as a secret is required. Make sure the `.pem` file is named `key.pem`, and run the following to create a secret. Instead of `ghpk` it should be the a lowercase string with the format `organization`-`repository`.

You can use this snippet to format it:
```bash
python -c "import re; repository=input('Enter repo name:\n');print(re.sub(r'[\W_]+','-', repository.lower()))"
```

You will also need the client id from the github app so you can apply it as environment variable

```bash
CLIENT_ID="githubAppClientId"
kubectl create secret generic ghpk -n fn-controller --from-file scripts/key.pem --from-literal "GH_CLIENT_ID=$CLIENT_ID"
```
This allows the controller to be able to checkout the repository where the results should be pushed to.

More details and options in [here](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki/Automatic-results-delivery)