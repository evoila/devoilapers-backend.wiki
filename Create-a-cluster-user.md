## Create a cluster user
In order to use the application a user has to be created on the cluster. What this actually means is that we have to create a service account, clusterroles and rolebindings in our cluster.

### Create a new user
To create a new user by using the provided yaml script we have to define a cluster unique prefix and nginx namespace first.
This can be done by executing:

```bash
export KUB_TEMP_PREFIX=user0
export NGINX_NAMESPACE=kube-system
```

where `user0` is our unqiue new user prefix and the kube-system where the nginx is deployed.
In the next step we will use the template in `.github/create_service_account.yaml`.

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
```

To replace the environment variables `$KUB_TEMP_PREFIX` in the ` new_user_template.yaml` file with the acutal value `user0` we can use the `envsubst` tool. The following script will create a new file called `new_user.yaml` with the prefix filled. Ensure that you use two different files for source and target.

```bash
envsubst < .github/create_service_account.yaml > new_user.yaml
```

Now we can apply the file to our cluster to create every kubernetes ressource that represents a user in our application.

```bash
kubectl apply -f new_user.yaml
```

After the file has been applied our cluster contains:
- A namespace called `user0-namespace`
- A clusterrole called `user0-role`
- A serviceaccount called `user0-user`
- A clusterrolebinding called `user0-clusterrolebinding`
