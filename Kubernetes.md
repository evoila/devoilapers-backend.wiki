# Kubernetes
## How to create a user and get the access token (Example in default namespace)

1. Create service account: `kubectl create serviceaccount user0`
2. Create yaml file to define a role (or pass directly): 
```yaml
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: default
  name: TestRole
rules:
- apiGroups: [""] # core API group
  resources: ["pods", "namespaces", "deployments", "services", "apps"]
  verbs: ["create", "delete", "get", "list", "watch"]
```
3. Create role in cluster: `kubectl apply -f .\role.yaml`
4. Map role to service account: `kubectl create clusterrolebinding TestRoleBinding --clusterrole=TestRole --serviceaccount=default:user0`
5. Get secret name of the role `kubectl get secrets` 
6. Get token of the role using the secret name  `kubectl get secrets user0-token-gbbf8 -o yaml`
7. Base64 decode the token