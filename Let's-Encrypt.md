### Prerequisites:

- A working domain name
   - Unfortunately you cannot create a cert using Let's Encrypt for a IP address only: [here's why](https://community.letsencrypt.org/t/certificate-for-public-ip-without-domain-name/6082/6)
- A working Let's Encrypt setup. With certificate generation/renewals provided elsewhere.
   - Let's Encrypt's getting started guide are great: [Getting started](https://letsencrypt.org/getting-started/)

Start of by preparing a directory inside your sys-API installation

`$ mkdir -p <sys-API install dir>/cert/temp`

Export a *.p12* from your Lets's Encrypt cert.

`<domain name>` = your domain name that you previously created a cert for <br>
`<password>` = a strong password <br>
`<sys-API install dir>` = directory where you run sys-API (~/sys-api) <br>

```
$ openssl pkcs12 -export \
-in /etc/letsencrypt/live/<domain name>/fullchain.pem \
-inkey /etc/letsencrypt/live/<domain name>/privkey.pem \
-out <sys-API install dir>/cert/temp/pkcswww.p12 \
-name cert -password pass:<password>
```
```
$ keytool \
-deststorepass <password> \
-importkeystore -destkeypass <password> \
-destkeystore <sys-API install dir>/cert/keystorewww.jks \
-srckeystore <sys-API install dir>/cert/temp/pkcswww.p12 \
-srcstoretype PKCS12 \
-srcstorepass <password> -alias cert
```

Then we need to edit our configuration file to enable HTTPS
```yaml
server:
  applicationContextPath: /v1
  applicationConnectors:
    - type: http
      port: 8080
    - type: https
      port: 8443
      keyStorePath: ./cert/keystorewww.jks
      keyStorePassword: <password>
      validateCerts: false
      validatePeers: false
  adminConnectors:
    - type: http
      port: 8081
      bindHost: 127.0.0.1
```

All done! You should now be able to use sys-API over HTTPS on port 8443