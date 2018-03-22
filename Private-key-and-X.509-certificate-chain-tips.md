If you are serving the Glowroot UI over HTTPS and/or serving gRPC over HTTPS, then you will need a PEM encoded X.509 certificate chain and a PEM encoded PKCS#8 private key without a passphrase.

Here are some tips for getting your private key and X.509 certificate chain into the required format. The examples below refer to `ui-key.pem` and `ui-cert.pem` but apply equally to `grpc-key.pem` and `grpc-cert.pem`.

### Private Key

* If your private key is an ASCII file with header `BEGIN PRIVATE KEY`, e.g.

  ```
  -----BEGIN PRIVATE KEY-----
  ...
  -----END PRIVATE KEY-----
  ```

  then it is already a PEM encoded PKCS#8 format private key, and this is your `ui-key.pem` file.

* If your private key is an ASCII file with header `BEGIN RSA PRIVATE KEY`, e.g.

  ```
  -----BEGIN RSA PRIVATE KEY-----
  ...
  -----END RSA PRIVATE KEY-----
  ```

  then you have a PEM encoded PKCS#1 format private key, and you need to convert it to a PEM encoded PKCS#8 format private key using [openssl pkcs8](https://www.openssl.org/docs/manmaster/man1/pkcs8.html), e.g.

  ```
  openssl pkcs8 -in myprivatekey -topk8 -nocrypt -out ui-key.pem
  ```

* If your private key is a binary file, then you need to convert it from a DER encoded private key to a PEM encoded PKCS#8 format private key using [openssl pkcs8](https://www.openssl.org/docs/manmaster/man1/pkcs8.html), e.g.

  ```
  openssl pkcs8 -inform DER -in myprivatekey -topk8 -nocrypt -out ui-key.pem
  ```

### X.509 Certificate Chain

* If your X.509 certificate chain is an ASCII file, e.g.

  ```
  -----BEGIN CERTIFICATE-----
  ...
  -----END CERTIFICATE-----
  ```

  then it is already PEM encoded, and this is your `ui-cert.pem` file.

* If your X.509 certificate is a binary file, then you need to convert it from DER encoded to PEM encoded using [openssl x509](https://www.openssl.org/docs/manmaster/man1/x509.html), e.g.

  ```
  openssl x509 -inform DER -in mycertificate -out ui-cert.pem
  ```
