Currently a single node will be able to deliver only to one destination. This is handled at deployment time, by setting:
```yaml
delivery:
  github:
    repository: <organization/repository>
```
or
```yaml
delivery:
  other:
    url: <platform url>
    auth_type: <Bearer|AzCopy|Basic>
```
in your values file.

## GitHub delivery
A GitHub apps private key as a kubernetes secret is required. Make sure the `.pem` file is named `key.pem`, and run the following to create a secret. Instead of `ghpk` it should be the a lowercase string with the format `organization`-`repository`.

You can use this snippet to format the secret name:
```bash
python3 -c "import re; repository=input('Enter repo name:\n');print(re.sub(r'[\W_]+','-', repository.lower()))"
```

You will also need the client id from the github app so you can apply it as environment variable.

```bash
CLIENT_ID="githubAppClientId"
kubectl create secret generic ghpk -n fn-controller --from-file key.pem=scripts/key.pem --from-literal "GH_CLIENT_ID=$CLIENT_ID"
```
This allows the controller to be able to checkout the repository where the results should be pushed to.
One more secret (if applicable) to create is related to the additional result delivery destination that is not github.

## Other delivery
It is possible for the controller to deliver the results automatically to other destinations. 

Just like the GitHub option, this requires a secret to exist with a label indicating the url/hostname involved.
The secret name is whichever you prefer.

The `token` env variable should be set to a:
- Bearer token
- pre-auth url to use with `AzCopy`
- Basic auth

To make it as broad as possible, the url should not include `http://` or `https://`. Basically the hostname.
```sh
secret_name="super-secret"
url=""
token=""

kubectl create secret generic -n fn-controller "${secret_name}" --from-literal="auth=${token}"

kubectl label secret "${secret_name}" -n fn-controller "url=${url}"