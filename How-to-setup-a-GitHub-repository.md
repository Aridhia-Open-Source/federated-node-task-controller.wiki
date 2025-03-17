In order for the Controller to work properly, it would need access to a GitHub repository.

This is facilitated by the GitHub Apps, and a pipeline template.

## GitHub Apps
Apps act like a Service Principle in Azure, basically granting permissions to automation tools. Check the [official documentation](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps) on how to create an App.

Apps can be installed at a repository level, and organizational level. In the latter case it can be specified whether the app can access all or a subset of repositories within it.

The expected App permissions are:
- Repository
  - Contents: Read and Write (To push results to a repo. Use `Read Only` if the setup requires two different apps for results and argoCD monitoring)
  - Metadata: Read Only (default)
  - Pull Requests: Read and Write
- Organization
  - Members: Read Only

Once the app has been created, it would need to be "installed" on the organization, or repository. See the [official docs](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app) for the details.

Once created, we would need to take note of the `Client ID`, create a `Client Secret`, and create a `Private Key`. It would be recommended to create one secret and key per controller deployment, just to have maximum granularity in case a specific access needs to be revoked. 

See how to setup the controller's secrets [here](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki/Quick-start).

### Secrets
Secrets will be used by the Federated Node ecosystem to link the node's users in Keycloak to the GitHub IdP. See the [How to deploy](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki/How-to-deploy) page.

### Private Key
Private keys for an app are a `.pem` file format. This will be used by the controller as a secret to push results to a github repository. It would firstly need to be exchanged for an access token, which then can be used to perform actions. 

For local testing, the [jwt.sh](https://github.com/Aridhia-Open-Source/federated-node-task-controller/blob/main/scripts/jwt.sh) script can be re-used for creating the token then used by the github CLI tool.

In case we want to restrict usage of this app to a selected list of IPs, this can be done by the `IP allow list` at the bottom of the App configuration page.

## Pipeline template
For consistency it would be better for having a pipeline template to handle the CRD modifications in a GitHub Action. The template can be found [here](https://github.com/Aridhia-Open-Source/pipelines/blob/main/.github/workflows/trigger-task.yml).

Besides consistency, another benefit of using templates is how easy it is to implement them in an action:
```yaml
name: Update Task Definition
run-name: update_crd
on:
  push:
    branches:
      - main

jobs:
  update:
    uses: Aridhia-Open-Source/pipelines/.github/workflows/trigger-task.yml@main
    with:
      DEST_BRANCH: <branch monitored by ArgoCD>
      TEMPLATE_PATH: <CRD FILE PATH>
    secrets:
      SA_TOKEN: <GitHub App token used to access the codebase>
```
In the example above, the pipeline triggers on `main` commits (this can be any branch name). Takes `TEMPLATE_PATH` contents from the trigger branch. Checks out `DEST_BRANCH` using `SA_TOKEN` as a auth token. Then adds `source.repository`, `user.idpID` and `user.username` to the `TEMPLATE_PATH` file and commits the changes.

These changes will then be picked up by ArgoCD and passed to the Controller.
A workflow event is summarised below:

![image](https://github.com/user-attachments/assets/8233d6a9-1ad3-4bcd-829f-b4ff4a957d38)
