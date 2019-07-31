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

## Google SMTP service configuration example:

1. Create "mail-config.yml" with settings:
```
mail-provider:
    host: smtp.gmail.com
    port: 587
    protocol: smtp
    username: mailuser@gmail.com
    password: mailpass
    properties:
        mail.smtp.starttls.enable: true
        ssl.trust: true
        mail.imap.ssl.enable: true
```
2. Setup google account

	2.1. Mail setup (`Settings -> Settings -> Forwarding and POP/IMAP`):

	* Status: IMAP is disabled: set to Enable IMAP

	2.2. Permission to use third-party applications in Google Apps setup (`Google Apps -> Account`)

	* On the left side of the menu, select the security tab
	* Find "Unreliable apps that have account access (Ненадежные приложения, у которых есть доступ к аккаунту)"
	* Click on "Share (not recommended)"
	* Activate insecure applications blocked