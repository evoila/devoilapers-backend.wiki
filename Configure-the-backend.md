## Configure the backend
The last step is to configure our backend. The backend contains a configuration file in `configs/appconfig.json`. The file contains relative paths so it is important to execute the application with the repository root as working directory, as written in the ReadMe.md file.

### Configure a kubernetes cluster
The config file contains a section called kubernetes. In this section the `server` can be configured. This is the kubernetes `server` that can be found in your kubeconfig file in `~/.kube/config`. 

```json
  "kubernetes": {
    "server": "https://192.168.80.129:8448",
    "certificate-authority": "/home/chris/.minikube/certs/ca.crt",
    "name": "minikube"
  }
```

If you have the certifcate data within your kubeconfig file, you have to extract and base64 decode it. This can be done using the following command:

```bash
cat ~/.kube/config | grep certificate-authority-data | awk -F ': ' '{print $2}' | base64 -d > ca.crt
```

### Configure the users
In the previous [step](https://github.com/evoila/devoilapers-backend/wiki/Create-a-cluster-user) we created a user with prefix `KUB_TEMP_PREFIX` `user0` which results in the following kubernetes ressources:

- A namespace called `user0-namespace`
- A clusterrole called `user0-role`
- A serviceaccount called `user0-user`
- A clusterrolebinding called `user0-clusterrolebinding`

In order to add the user to the configuration we have to readout the service-account token first. The token can be printed by using the following command:

```bash
kubectl -n $KUB_TEMP_PREFIX-namespace describe secret $(kubectl -n $KUB_TEMP_PREFIX-namespace get secret | (grep $KUB_TEMP_PREFIX-user || echo "$_") | awk '{print $1}') | grep token: | awk '{print $2}'
```

The last step is to create an user object in the `users` array in the config file. The following example shows how this would look like:

```
...
  "users": [
    {
      "name": "user0",
      "password": "user0PlaintextPassword",
      "kubernetes_access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6Il9aV0F1RnNOSEV0VllHVWt3UmVPTFlGTWpFb1g2RHRCNzA2TVRsV2NLRlkifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlcm5ldGVzLWRhc2hib2FyZCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJrdWJlcm5ldGVzLWRhc2hib2FyZC10b2tlbi14N2Q3eCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJrdWJlcm5ldGVzLWRhc2hib2FyZCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6IjgyZDBjNTMyLTNhN2YtNGNlOC1hY2ZjLTNmY2Y3MDU5NWE2ZSIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDprdWJlcm5ldGVzLWRhc2hib2FyZDprdWJlcm5ldGVzLWRhc2hib2FyZCJ9.DafDiqQFz1DSDQlF8XNDk20x7JCEsYWeAXYzxdVHNt5Q82ukbsYWhHvUTLP_paZO1KpfOokl-m-zjVncCaD8PltDdL-xFGqJuHZ-0qqK3S8jJEIaKNo4foXRmZA56I8UaubuulATKc-busblViQ8MfLG9R0jmWWhqkQCTKWu1duiEx2E3QCZFL7WelkAi3XoEmYhHNAALERA03ZyItA1vkbHoHbA4-e8xZDOuGogBPqFWOWO30IXftRxGm1y8UX-JCqHhhG0BIAP_Jl9NzA_lXaV18wgTPSF2wcD5HSPHhJZ3U4fnu93Ojq0iqVtkJ_9uS83Sif6tOAKYXa1HWZzeA",
      "kubernetes_namespace": "user0-namespace",
      "role": "admin"
    },
...
```

## Start the app with a config file:
To start the application with the config file we have to pass the parameters `start -c configs/appconfig.json`. If your config file has relative paths, then ensure you have set the correct working directory for the application.