There are 2 things to setup:
- ArgoCD monitoring the repository/branch where the CRD is stored (and subjected to the PR-pipeline process), see [here](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/wiki/Installing-ArgoCD#add-an-application) on how to add an application.
- Let the controller know where to find credentials details for the repo on where to push the results (can be some other than the previous step)

A github apps private key as a secret is required. Make sure the `.pem` file is named `key.pem`, and run the following to create a secret. Instead of `ghpk` it should be the a lowercase string with the format `organization`-`repository`.

You can use this snippet to format it:
```bash
python -c "import re; repository=input('Enter repo name:\n');print(re.sub(r'[\W_]+','-', repository.lower()))"
```

You will also need the client id from the github app so you can apply it as environment variable

```bash
CLIENT_ID="githubAppClientId"
kubectl create secret generic ghpk -n controller --from-file scripts/key.pem --from-literal "GH_CLIENT_ID=$CLIENT_ID"
```
This allows the controller to be able to checkout the repository where the results should be pushed to.

## WARNING
At the current state, the way a user identity on the FN is matched with the GitHub one, is via email addresses. So the two identities have to have the same ones. However in GitHub, you can be provided with a `no-reply` (<user_id>+<user_name>@users.noreply.github.com) one when submitting a PR, but this is not working properly during the user creation process in the FN.

We are working on addressing this bug and hopefully sooner than later it won't be an issue.
To get around this you can either select another email address when making changes via the github UI, or if the option is not there, add another email via `Settings` -> `Emails` in github.


## On the Federated Node

Before the Task Handler can effectively trigger a task, the federated node needs to know that the user exists and has permission to access the dataset.

Assuming `FEDERATED_NODE` is the address where the node is deployed at, and `PASSW` is the amdin password, get an admin token:
```sh
TOKEN=$(curl --location "${FEDERATED_NODE}/login" \
   --header "Content-Type: application/x-www-form-urlencoded" \
   --data-urlencode "username=admin" \
   --data-urlencode "password=$PASSW" | jq -r '.token')
```

If a dataset is not mapped on the FN, create one with
```sh
curl --location "${FEDERATED_NODE}/datasets/" \
   --header 'Content-Type: application/json' \
   --header "Authorization: $TOKEN" \
   --data '{
	"name": <db name>,
	"host": <db host>,
	"port": 5432,
	"username": <db user>,
	"password": <db password>
}'
```
As output you would get an id to be used in the next request as `dataset_id` field.

Replace the USER_EMAIL with the actual email address the user is going to use on github.
```sh
curl --location "${FEDERATED_NODE}/datasets/token_transfer" \
   --header 'Content-Type: application/json' \
   --header "Authorization: $TOKEN"\
   --data-raw '{
	"title": "Test DAR",
	"project_name": "project1",
	"requested_by": {
		"email": "$USER_EMAIL"
	},
	"description": "testing more projects. A secret one!",
	"proj_start": "2024-10-01",
	"proj_end": "2025-02-25",
	"dataset_id": 2
}'
```

## On GitHub
_ASSUMPTION_: the github repo has been setup with the required pipelines, see the example repo [here](https://github.com/Aridhia-Open-Source/Federated-Node-Example-App/blob/pipe-test/.github/workflows/triggertask.yml)

Once the user has been created on the FN, a PR can be created targeting the file and branch monitored by ArgoCD with the required info. Upon approval and merge, the pipeline should append the pr author info to the file, and argoCD will apply those changes to the cluster.

This in turn will be picked up by the controller, which will:
- link the github user identity in the internal keycloak server
- trigger a task via the FN API on behalf of the user
- waits for it to finish and fetches the results
- the results will then be pushed to the repo under a branch called `<task_id>-results` and the path `results/<task_id>/<task_id>.tar.gz`