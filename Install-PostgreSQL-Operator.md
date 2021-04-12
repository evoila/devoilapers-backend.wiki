## Crunchydata PostgreSQL Operator
The crunchydata PostgreSQL operator provides utilities to create and manage postgres databases.

### Prerequisite
Ensure that the [Operator Lifecycle Manager(OLM)](https://github.com/evoila/devoilapers-backend/wiki/Install-Operator-Lifecycle-Manager) is installed
  
### Install the operator
In order to deploy a postgres operator in version 4.6.2 you can execute the script in the `./script` directory. The script will turn tls authentification off and use basic authentification instead to overcome ssl passthrough problems with ingress. You may want to do int using loadbalancers to overcome this problem. But for now we stick with an ingress. **Ensure the working directory is the repository root**:

```
./scripts/InstallPostgresOperator.sh
```

The script will ask for a _pgo username_ and a _pgo password_. They are used to access the operator api from outside of the cluster. Ensure you are using a good password. Please also ensure that you know the username and the password to configure the backend config later on.

To make the operator/pgo accessible from outside of the cluster **you must** deploy an ingress with certificates aswell.
Therfore you have to create an tls secret in the operator namespace `pgo`. If you want to use self signed certificates you can look into the [wiki page](https://github.com/evoila/devoilapers-backend/wiki/Generate-self-signed-certificate) of how to generate them. Keep in mind that the certificate must be valid for the hostname that you will specify after the secret deployment.

```
kubectl create secret tls pgoservicetls --cert=path/to/cert/file --key=path/to/key/file -n pgo
```

After the secret is successfully deployed. We can deploy the ingress to make the operator accessible from outside. The following script will ask for a pgo hostname. If youre domain is ingress.local your a valid hostname would be `pgo.ingress.local`.  **Ensure the working directory is the repository root**. 

```
./scripts/InstallPostgresOperator.sh
```


More information about deployment PostgreSQL Operator in this way can be found here: https://access.crunchydata.com/documentation/postgres-operator/4.6.2/quickstart/
