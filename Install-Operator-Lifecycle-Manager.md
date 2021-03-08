## Operator Lifecycle Manager 
The Operator Lifecycle Manager (olm) is a management framework for extending Kubernetes with Operators. It is the base of all other used operators.


### Installation
The olm can be installed by executing the following commands:

```
kubectl apply -f https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.17.0/crds.yaml
kubectl apply -f https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.17.0/olm.yaml
```

More information about OLM can be found [here](https://github.com/operator-framework/operator-lifecycle-manager).
