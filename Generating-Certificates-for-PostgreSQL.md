Use these commands to generate CAs 

```
export CN=my.domain.de

# generate tls key
openssl req -new -x509 -days 365 -nodes -text -out tls_private.crt -keyout tls_private.key -subj "/CN="$CN
chmod og-rwx tls_private.key

# generate root ca
openssl req -new -nodes -text -out root_ca.csr -keyout root_ca.key -subj "/CN="$CN
chmod og-rwx root_ca.key

# on some linux systems remove /etc/ssl/openssl.cnf
openssl x509 -req -in root_ca.csr -text -days 3650 -extfile /etc/ssl/openssl.cnf -extensions v3_ca -signkey root_ca.key -out root_ca.crt

openssl req -new -nodes -text -out tls_private.csr -keyout tls_private.key -subj "/CN="$CN
chmod og-rwx tls_private.key

openssl x509 -req -in tls_private.csr -text -days 365 -CA root_ca.crt -CAkey root_ca.key -CAcreateserial -out tls_private.crt
```