## Elastic ECK Operator
The elastic ECK Operator provides utilities to create and manage elasticsearch and kibana instances.

### Prerequisite
Ensure that the [Operator Lifecycle Manager(OLM)](https://github.com/evoila/devoilapers-backend/wiki/Install-Operator-Lifecycle-Manager) is installed
  
### Install the operator
The deployment of a eck operator can be done by executing:

```
kubectl apply -f https://download.elastic.co/downloads/eck/1.4.0/all-in-one.yaml
```

Operators logs can be seen by by executing (optional):
```
kubectl -n elastic-system logs -f statefulset.apps/elastic-operator
```

More information about ECK and its services can be found here: https://www.elastic.co/guide/en/cloud-on-k8s/current/index.html