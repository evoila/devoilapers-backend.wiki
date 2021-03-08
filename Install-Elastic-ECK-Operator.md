## Prerequisite
- Operator Lifecycle Manager(OLM) installed
 
If not, check out this site to install OLM:
 
https://github.com/evoila/devoilapers-backend/wiki/Operator-Lifecycle-Manager-installation

## Deploy Elastic Cloud on Kubernetes(ECK)
- Install custom resource definitions and the operator with its RBAC rules:
```
kubectl apply -f https://download.elastic.co/downloads/eck/1.3.1/all-in-one.yaml
```
- Monitor the operators logs(optional):
```
kubectl -n elastic-system logs -f statefulset.apps/elastic-operator
```
More information about ECK and its services can be found here: https://www.elastic.co/guide/en/cloud-on-k8s/current/index.html