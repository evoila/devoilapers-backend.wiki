In order to create an MinIO bucket with compatible S3 api you can you a script within the `scripts `directory. The script will ask for a hostname. If your domain is ingress.local then `minio.ingress.local` would be a valid hostname. Additonally you have to provide an username and a password. You **must** ensure that your password is at least 9 characters long. **Ensure you using the repository root as the working directory**. 

If you use an different storage type as the specified _gluster-heketi_ you have to change it beforehead in the `scripts/yaml/InstallMinIOS3forBackupTesting.yaml` file.

```
./scripts/InstallMinIOS3forBackupTesting.sh
```

