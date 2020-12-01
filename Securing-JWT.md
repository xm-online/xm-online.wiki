# Securing JWT

To securing JWT, generate a new secured keypair:
```bash
keytool -genkeypair -dname <yout-dname> -alias selfsigned -storetype PKCS12 -keyalg RSA -keysize 2048 -keystore keystore.p12 -validity 3650
```

As those keys must be kept secret, you should store them in a secure way for your production profile. It can be set up using the property configuration:
```
APPLICATION_KEYSTORE_FILE=/path/to/keystore.p12
APPLICATION_KEYSTORE_PASSWORD=<password>
APPLICATION_PRIVATE_KEY=<key body in PKCS fromat>
```

Extract public key from keystore like:
```
openssl pkcs12 -info -in keystore.p12
```

Commit and push public key into config repository `./config/public.cer`

Restart `xm-uaa` and then `xm-ms-config` so it fetches new public key from repository. Then restart all microservices to re-read certificate.