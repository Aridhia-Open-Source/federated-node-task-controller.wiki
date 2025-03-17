This is what the CRD is expected to look like in the github. The pipeline template will then add the `source` field, reporting the current organization and repository, and the `user` field with the github user id and username.

```yaml
apiVersion: tasks.federatednode.com/v1
kind: Analytics
metadata:
  name: test-task-1
spec:
  dataset:
    name: testing2
  image: aridhia-open-source/rtest:latest-dev
  project: project1
  results:
    git:
      repository: Aridhia-Open-Source/Federated-Node-Example-App
```
Everything under `spec` should be provided by the user/researcher.