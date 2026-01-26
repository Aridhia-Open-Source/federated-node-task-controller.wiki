## Version 1.8.0 or higher
There is one thing to setup:
- ArgoCD monitoring the repository/branch where the CRD is stored (and subjected to the PR-pipeline process), see [here](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/wiki/Installing-ArgoCD#add-an-application) on how to add an application.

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


## On GitHub
_ASSUMPTION_: the github repo has been setup with the required pipelines, see the setup github [page](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki/How-to-setup-a-GitHub-repository)

A PR can be created targeting the file and branch monitored by ArgoCD with the required info. Upon approval and merge, argoCD will apply those changes to the cluster.

This in turn will be picked up by the controller, which will:
- trigger a task via the FN API
- waits for it to finish and fetches the results
- the results will then be pushed to the repo under a branch called `<task_id>-results` and the path `results/<task_id>/<task_id>.tar.gz`
