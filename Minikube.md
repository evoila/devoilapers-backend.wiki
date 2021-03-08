## Minikube
Minikube is a local Kubernetes cluster which is easy to setup.

### Environment
For this guide we will use a Ubuntu-20.04 environment, but it should be fine on any Linux distribution. On windows you have to ensure that you are not using docker, because we will use the ingress-nginx plugin which is not available for docker on windows.

### Installation
In order to install Minikube we have to install docker first. The guide to docker can be found on the offical [docker website](https://docs.docker.com/engine/install/ubuntu/). You have to ensure that docker can run without root permissions. A guide to achieve that can also be found on the docker website [here](https://docs.docker.com/engine/install/linux-postinstall/).

The installation guide for Minikube can be found on the offical [Minikube website](https://minikube.sigs.k8s.io/docs/start)
In a nutshell it can be installed by executing.

```bash
 curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
 sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Setup
In order to get the cluster up an running you can execute `minikube start`. Since we want to use the nginx-ingress we have to activate it. This can be done by executing `minikube addons enable ingress`.