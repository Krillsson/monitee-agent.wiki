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

```bash
#!/bin/bash
#set -x
# don't use ~ in this file as certbot is most likely ran as root
# if you think there are problems: remove last backslash on line 23 and 33 and the whole lines 34 and 24
# if you want to see what it's doing. Uncomment line 2
# don't put trailing slash in the variables

#i.e sys_api_dir='/home/<user>/sys-api'
sys_api_dir=''
# i.e lets_encrypt_cert='/etc/letsencrypt/live/<mydomain.com>'
lets_encrypt_cert_dir=''
# generated strong password (same as keyStorePassword in configuration.yml)
password=''
# admin port from configuration.yml
admin_port='8081'

rm -fr "$sys_api_dir"/cert/temp
mkdir -p "$sys_api_dir"/cert/temp

openssl pkcs12 -export \
-in "$lets_encrypt_cert_dir"/fullchain.pem \
-inkey "$lets_encrypt_cert_dir"/privkey.pem \
-out "$sys_api_dir"/cert/temp/pkcswww.p12 \
-name cert \
-password pass:"$password" \
2>/dev/null

keytool -deststorepass "$password" \
-importkeystore \
-destkeypass "$password" \
-destkeystore "$sys_api_dir"/cert/temp/keystorewww.jks.new \
-srckeystore "$sys_api_dir"/cert/temp/pkcswww.p12 \
-srcstoretype PKCS12 \
-srcstorepass "$password" \
-alias cert \
2>/dev/null

mv "$sys_api_dir"/cert/temp/keystorewww.jks.new "$sys_api_dir"/cert/keystorewww.jks
rm -r "$sys_api_dir"/cert/temp

CODE=$(curl -s -o /dev/null -w "%{http_code}" -X POST http://127.0.0.1:"$admin_port"/tasks/reload-ssl)

if [[ "${CODE}" != "200" ]]; then
  echo "On no did not renew cert!"
fi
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