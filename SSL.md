1. Extract the private key:

**openssl pkcs12 -in [yourfile.pfx] -nocerts -out [keyfile-encrypted.key] -nodes**

2. Extract the certificate:

**openssl pkcs12 -in [yourfile.pfx] -clcerts -nokeys -out [certificate.crt]**

3. intermediate:

**openssl pkcs12 -in mycerts.pfx -cacerts -out myissuercerts.cer**



4. Decrypt your private key  (Be very careful who can view it!!!!!)

**openssl rsa -in [keyfile-encrypted.key] -out [keyfile-decrypted.key]**

* Check a private key

**openssl rsa -in privateKey.key -check**

* Check a certificate

**openssl x509 -in certificate.crt -text -noout**






