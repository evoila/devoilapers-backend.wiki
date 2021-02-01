## Prerequisite
- Operator Lifecycle Manager(OLM) installed
 
If not, check out this site to install OLM:
 
https://github.com/evoila/devoilapers-backend/wiki/Operator-Lifecycle-Manager-installation

## Deploy PostgreSQL Operator
 1. First way
- Create a namespace for the operator
```
kubectl create namespace pgo
```
- Deploy the operator into the above namespace
```
kubectl apply -f https://raw.githubusercontent.com/CrunchyData/postgres-operator/v4.6.0/installers/kubectl/postgres-operator.yml
```
More information about deployment PostgreSQL Operator in this way can be found here: https://github.com/CrunchyData/postgres-operator

 2. Second way

 - Create services and pods in namespace my-posgresql
```
kubectl create -f https://operatorhub.io/install/postgresql.yaml
```
More information about deployment PostgreSQL Operator in this way can be found here: https://operatorhub.io/operator/postgresql