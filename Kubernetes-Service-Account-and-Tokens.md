## To list all available ServiceAccount
```
kubectl get serviceaccounts --all-namespaces
```
## To create a ServiceAccount Objects
```
kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ${accountname}
  namespace: $accounnamespace} // namespace will be default if no namespace is provided
EOF
```
## To get a complete dumb of a ServiceAccount object:
```
kubectl get serviceaccounts/${accountname} -o yaml
```
and an example output will look like this
```
apiVersion: v1
kind: ServiceAccount
metadata:
  creationTimestamp: 2015-06-16T00:12:59Z
  name: ${accountname}
  namespace: ${accountnamespace}
  resourceVersion: "272500"
  uid: 721ab723-13bc-11e5-aec2-42010af0021e
secrets:
- name: ${yournamespace}-token-bvbk5
```
 - Here you see your secret filename in the same namespace of the service account, which contains the tokens dedicated to the account
 - To view the secret
```
kubectl get secret ${secretname} -o yaml -n ${namespace}
```
 - You can also inspect this by using K8s Dashboard