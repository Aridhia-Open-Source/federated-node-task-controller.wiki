This is what the CRD is expected to look like in the github.

Can be manually applied on the cluster directly for testing purposes

## Version 1.8.0 or newer
```yaml
apiVersion: tasks.federatednode.com/v1
kind: Analytics
metadata:
  name: test-task-1
spec:
  image: aridhia-open-source/rtest:3.0-dev
```


## Version 1.7.0 or older
 The pipeline template will then add the `source` field, reporting the current organization and repository, and the `user` field with the github user id and username.

```yaml
apiVersion: tasks.federatednode.com/v1
kind: Analytics
metadata:
  name: test-task-1
spec:
  image: aridhia-open-source/rtest:3.0-dev
  project: project1
```
Everything under `spec` should be provided by the user/researcher.
