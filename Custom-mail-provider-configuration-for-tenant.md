# General information

Some tenants need to setup custom SMTP server for sending mails. 

For this purpose there is possibility to use custom mail provider through tenant configuration.

**NOTE:** this functionality is enabled for microservices `entity` and `UAA`.

By default XM will use mail provider configured in `application.yml`.

# Configuration

To enable custom email provider you need to create configuration file in `ms-config` according to name pattern:
```
/config/tenants/{tenantName}/mail-config.yml
```

This file configures standard `org.springframework.mail.javamail.JavaMailSender` so you can use all the properties as in Spring application config file. 

There is `mail-config.yml` content example:
```
mail-provider:
    host: localhost
    port: 25
    protocol: smtp
    username: mailuser
    password: mailpass
    properties:
        mail.smtp.starttls.enable: true
        ssl.trust: true
        mail.imap.ssl.enable: true
    # ... other mail properties
``` 