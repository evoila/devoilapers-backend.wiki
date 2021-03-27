To generate self signed certificates we can use OpenSSL to generate them. Within the `scripts` directory you will find an script called GenerateSelfsignedCertificates. The script will ask you for a _CN_. This is your hostname that you would like to specificy. If your domain i.e. is ingress.local and you would like to issue a certificate for an pgo ingress you could use `pgo.ingress.local` as a CN. You can execute it the script with the following command:

```
./scripts/GenerateSelfsignedCertificates
```

As a result several files get generated. The files you will propably heavily use are:
- public tls key (Kubernetes: tls.crt): `server.crt`
- private tls key (Kubernetes: tls.key): `server.key`
- root ca (Kubernetes: ca.crt): `root.crt`

If your script runs into an error. You may do not have an openssl config in `/etc/ssl/openssl.cnf`. You can try to delete -extfile /etc/ssl/openssl.cnf from the script.