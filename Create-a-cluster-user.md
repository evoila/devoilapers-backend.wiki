## Create a cluster user
In order to use the application a user has to be created on the cluster. What this actually means is that we have to create a service account, clusterroles and rolebindings in our cluster.

### Create a new user
To create a new user by using the provided yaml script we have to define a cluster unique prefix first.
This can be done by executing:

```bash
export KUB_TEMP_PREFIX=user0
```

where `user0` is our unqiue new user prefix.
In the next step we have to save the following yaml script to a file called `new_user_template.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  labels:
    pgo-created-by: githubcicd
    pgo-installation-name: devtest
    vendor: crunchydata
  name: $KUB_TEMP_PREFIX-namespace
---
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: $KUB_TEMP_PREFIX-role
  namespace: $KUB_TEMP_PREFIX-namespace
rules:
- apiGroups: ["", "elasticsearch.k8s.elastic.co", "kibana.k8s.elastic.co", "crunchydata.com"]
  resources: ["services", "secrets", "elasticsearches", "kibanas", "pgclusters", "pgreplicas"]
  verbs: ["get", "list", "watch", "create", "update", "delete", "patch"]
---
kind: ServiceAccount
apiVersion: v1
metadata:
  name: $KUB_TEMP_PREFIX-user
  namespace: $KUB_TEMP_PREFIX-namespace
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: $KUB_TEMP_PREFIX-rolebinding
  namespace: $KUB_TEMP_PREFIX-namespace
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: $KUB_TEMP_PREFIX-role
subjects:
- kind: ServiceAccount
  name: $KUB_TEMP_PREFIX-user
  namespace: $KUB_TEMP_PREFIX-namespace