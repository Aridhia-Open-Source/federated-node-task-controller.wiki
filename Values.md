|path|field|description|default|
|-|-|-|-|
|installCRDs||Flag whether to install CRDs|`true`|
|-|-|-|-|
|controller|tag|The docker image tag to use to deploy the controller. Mostly for deployment purpouses|Chart `AppVersion`|
|controller|skipUserAuth |Toggle the user verification, which will require github idp, and permission granted via the FN api|`true`|
|-|-|-|-|
|namespaces|controller|Namespace where the controller will be deployed at|`fn-controller`|
|namespaces|keycloak|Namespace where the keycloak statefulset is (depends on the federated node values)|`keycloak`|
|namespaces|tasks|Namespace where the tasks are created (depends on the federated node values)|`tasks`|
|-|-|-|-|
|storage|capacity|Amount of persistent storage to allocate|`1Gi`|
|storage.azure|secretName|Kubernetes secret name where the Azure Storage Account info are stored in|-|
|storage.azure|shareName|Storage account file share name|-|
|-|-|-|-|
|storage.nfs|provisioner|(untested)|-|
|storage.nfs|url|(untested)|-|
|storage.nfs|path|(untested)|-|
|-|-|-|-|
|storage.local|path|Localhost path where the controller will use to persist data|-|
|-|-|-|-|
|resources.limits|cpu|Default resource maximum limit for CPU usage|`200m`|
|resources.limits|memory|Default resource maximum limit for RAM usage|`1Gi`|
|-|-|-|-|
|idp.github|secret_name|Kubernetes secret where the github app credentials are stored in|-|
|idp.github|secret_key|Key within the kubernetes secret where the client secret is|-|
|idp.github|clientid_key|Key within the kubernetes secret where the client id is|-|
|idp.github|orgAndRepo|The repository and organization from where the users are supposed to send tasks from|-|
|-|-|-|-|
|delivery.github|repository|Repository where the results will be delivered to|-|
|delivery.other|url|Url where the results will be delivered to. Needs a secret in place with the authentication needed|-|
|delivery.other|auth_type|Authentication type for the previous setting. Possible values: `Basic`, `Bearer`, `AzCopy`|-|
|-|-|-|-|

Everything under `global` should be only used when the Task Controller is installed as subchart.
|global|host|Hostname the federated node is hosted at|-|
|global|namespaces|Instead of declaring `namespaces` on the Federated Node root values, should be there so they can be shared across charts|-|
