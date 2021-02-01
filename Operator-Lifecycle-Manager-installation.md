## How to install OLM
In order to deploy operators on your K8s Cluster, first, you will need  Operator Lifecycle Manager(OLM)  a tool to help manage the Operators running on your cluster.
There are 2 ways where you can install OLM,
- First using scripted if you have curl available:
```
curl -L https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.17.0/install.sh -o install.sh
chmod +x install.sh
./install.sh v0.17.0 
```
- Another way is to install manually by Kubectl commands
```
kubectl apply -f https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.17.0/crds.yaml
kubectl apply -f https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.17.0/olm.yaml
```
More information about OLM can be found here :
https://github.com/operator-framework/operator-lifecycle-manager
