## Crunchydata PostgreSQL Operator
The crunchydata PostgreSQL operator provides utilities to create and manage postgres databases.

### Prerequisite
Ensure that the [Operator Lifecycle Manager(OLM)](https://github.com/evoila/devoilapers-backend/wiki/Install-Operator-Lifecycle-Manager) is installed
  
### Deploy PostgreSQL Operator
In order to deploy a postgres operator you have to create a reserved namespace "pgo" first. This can be done by executing:

```
kubectl create namespace pgo
```

If the namespace is created you can install the operator by executing:
```
kubectl apply -f https://raw.githubusercontent.com/CrunchyData/postgres-operator/v4.6.1/installers/kubectl/postgres-operator.yml
```
More information about deployment PostgreSQL Operator in this way can be found here: https://github.com/CrunchyData/postgres-operator
