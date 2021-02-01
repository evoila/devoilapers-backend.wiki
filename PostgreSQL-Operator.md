## Deploy PostgreSQL Operator
- Create a namespace for the operator
```
kubectl create namespace pgo
```
- Deploy the operator into the above namespace
```
kubectl apply -f https://raw.githubusercontent.com/CrunchyData/postgres-operator/v4.6.0/installers/kubectl/postgres-operator.yml
```
More information about PostgreSQL Operator can be found here : https://github.com/CrunchyData/postgres-operator