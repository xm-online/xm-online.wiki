# How to configure UAA
## Root element and types

The UAA configuration file starts with the `---` and then contains different configuration elements:
```yaml
---
...
...
```
## Security

* `security` - a container for UAA security settings.
  * `defaultUserRole` - default user role in the system.
  * `passwordExpirationPeriod` - number of days after which the password will be inactive.
  * `maxPasswordAttempts` - the maximum number of times a user can try to enter an incorrect password.
  
### Example
```yaml
security:
    defaultUserRole: ROLE_USER
    passwordExpirationPeriod: 30
    maxPasswordAttempts: 3
```
## LDAP integration configuration

* `ldap` - a container for UAA integration configuration with Domain Controller over LDAP.
  * `domain` - a part of user login which follows after "@".
  * `providerUrl` - LDAP connection URL.
  * `type` - supported values: OPEN_LDAP, ACTIVE_DIRECTORY. Optional parameter. By default: OPEN_LDAP 
  * `systemUser` - system LDAP user which used for searching user groups (must have read permissions)
  * `systemPassword` - system LDAP user password
  * `groupSearchBase` - the base DN from which the search for group membership should be performed.
  * `groupSearchSubtree` -  enable searching of the entire tree below the `groupSearchBase`.
  * `userDnPattern` - pattern which are used as potential DN matches.
  * `attribute` - LDAP user attribute mapping container
     * key - XM UserDTO field, value - LDAP attribute name
  * `role` - a container for roles configuration.
    * `defaultRole` - default role which will be assigned if no one role is matched
    * `mapping` - LDAP role mapping to the XM roles.
      * key - LDAP CN of the group, value - XM role.

### Example
```yaml
ldap:
  - domain: xm.com
    providerUrl: ldap://localhost:1389
    systemUser: uid=test@xm.com,ou=Users,dc=xm,dc=com
    systemPassword: test
    groupSearchBase: ou=Groups,dc=xm,dc=com
    groupSearchSubtree: true
    userDnPattern: uid={0},ou=Users,dc=xm,dc=com
    attribute:
      firstName: givenName
      lastName: sn
    role:
      defaultRole: ROLE-DEFAULT-USER
      mapping:
        role-user: ROLE-USER
        role-admin: SUPER-ADMIN
```
## External authentifcation configuration
* `social` - a container with array of integration configuration for each authentifcation over oAuth 2.0. 
  * `providerId` - a provider identification, it's can be the name of the provider (`facebook`, `google` etc).
  * `clientId`- a client ID from the external system.
  * `clientSecret` - a client secret from the external system.
  * `authorizeUrl` - a external system URL for the authorization initialization.
  * `useParametersForClientAuthentication` - if `true` then `clientId` and `clientSecret` will be placed in URL, else in headers. By default: `true`.
  * `accessTokenUrl` - a external system URL for exchanging a code to the token.
  * `scope` - defines the specific actions applications can be allowed to do on a user's behalf.
  * `userInfoUri` - a external system URL to fetch user information.
  * `tokenStrategy` - defines the way to pass token to fetch user information. It could has values: `AUTHORIZATION_HEADER` or `ACCESS_TOKEN_PARAMETER` or `OAUTH_TOKEN_PARAMETER`. By default: `AUTHORIZATION_HEADER`
  * `createAccountAutomatically` - allows create new account in the UAA. By default:`true`.
  * `baseUrl` - defines UAA callback prefix.
  * `userInfoMapping` - a container with external user infromation mapping to use the UAA account. It's path field like `response.user_info.first_name` or simple `family_name`.
    * `id` - mapping for the account ID. It is required for authentication detection.
    * `name` - mapping for the account name.
    * `firstName` - mapping for the account first name.
    * `lastName` - mapping for the account last name.
    * `email` - mapping for the account email.
    * `username` - if set, UAA will try to use it as nickname, and it should be unique.
    * `profileUrl` - mapping for the account profile URL.
    * `imageUrl` - mapping for the account avatar URL.
    * `phoneNumber` - mapping for the account phone number.
    * `langKey` - mapping for the account preferred language.

### Example
```yaml
social:
    - providerId: google
      clientId: <clientId>
      clientSecret: <clientSecret>
      authorizeUrl: https://accounts.google.com/o/oauth2/v2/auth
      accessTokenUrl: https://www.googleapis.com/oauth2/v4/token
      scope: 'https://www.googleapis.com/auth/userinfo.profile https://www.googleapis.com/auth/userinfo.email'
      userInfoUri: https://www.googleapis.com/oauth2/v3/userinfo      
      userInfoMapping:
        id: sub
        name: name
        firstName: given_name
        lastName: family_name
        email: email
        username:
        profileUrl: link
        imageUrl: picture
        phoneNumber: 
        langKey: locale    
```

## OTP registration and authorization configuration

* Add `ACCOUNT.AUTHORIZE` & `ACCOUNT.OTP.SEND` permissions to `ROLE_ANONYMOUS`
* Update uaa.uml to configure otp send interval time and communication

### Example
```yaml
security:
  # ...
  otpThrottlingTimeIntervalInSeconds: 30
  otpThrottlingLifeTimeInSeconds: 60
communication:
  enabled: true
  notifications:
    auth-otp:
      channels:
        sms:
          key: SMS_NOTIFICATION
          templateName: authOtpEmail
          type: Twilio
        email:
          key: EMAIL_NOTIFICATION
          templateName: authOtpEmail
          titleKey: email.auth.otp.title
          type: TemplatedEmail
    tfa-otp:
      channels:
        email:
          key: NOTIFICATION
          templateName: tfaOtpEmail
          titleKey: email.tfa.otp.title
          type: TemplatedEmail
```

* `otpThrottlingTimeIntervalInSeconds` - otp code send time interval in seconds. Default value is 30s, if missing
* `otpThrottlingLifeTimeInSeconds` - otp code expiration time in seconds. Default value is 60s, if missing
* `communication` - [ms-communication](https://github.com/xm-online/tmf-ms-communication) will be used for message sending if enabled
  * `auth-otp` - OTP authorization process notifications name
    * `notifications` - notification messages list
      * `channels` - channels to send notification by 
        * `email` - see [OtpChannelType](https://github.com/xm-online/xm-uaa/blob/master/src/main/java/com/icthh/xm/uaa/domain/OtpChannelType.java)
          * `key` - key to [ms-communication](https://github.com/xm-online/tmf-ms-communication) channels configuration
          * `templateName` - message template name
          * `titleKey` - used for email message to build message subject
          * `type` - communication message type

If using [ms-communication](https://github.com/xm-online/tmf-ms-communication) for message sending:

- configure your topic-spec.yml for kafka communication
- (Optional) create notification message template for EMAIL by path: `/config/tenants/{tenantKey}/communication/emails/**/{langKey}.ftl`
- (Optional) create notification message template for TWILIO by path: `/config/tenants/{tenantKey}/communication/twilio/{templateName}/{langKey}.ftl`
- configure communication.yml

### Example
```yaml
---
channels:
  twilio:
    - key: SMS_NOTIFICATION
      accountSid: ###
      authToken: ###
      senderPhoneNumber: ###
```

* `channels` - messaging channels implemented in [ms-communication](https://github.com/xm-online/tmf-ms-communication)
  * `twilio` - see [MessageType](https://github.com/xm-online/tmf-ms-communication/blob/master/src/main/java/com/icthh/xm/tmf/ms/communication/domain/MessageType.java) for possible values 
    * `key` - notification key to configure channels for
    * `accountSid` - twilio sid
    * `authToken` - twilio auth token
    * `senderPhoneNumber` - twilio phone number

If communication is disabled you can configure message sending by:

- creating a lep for MSISDN channel [UserMessagingService](https://github.com/xm-online/xm-uaa/blob/master/src/main/java/com/icthh/xm/uaa/service/messaging/UserMessagingService.java)
- update spring.mail configuration in application properties for EMAIL channel


## Public Settings configuration

* `publicSettings` - a container for public settings.
  * `passwordSettings` - password settings container.
    * `minLength` - minimun password length.
    * `maxLength` - maximun password length.
    * `enableBackEndValidation` - defines the server side validation (true/false).
  * `passwordPolicies` - password policies settings container.
    * `pattern` - regular expression string that will be applied to password.
    * `patternMessage` - object with translations of messages that describes policy requirements
  * `passwordPoliciesMinimalMatchCount` - number of required password policies passed to accept password.

### Example
```yaml
publicSettings:     
      passwordSettings:
        minLength: 8
        maxLength: 12
        enableBackEndValidation: true
      passwordPolicies:
        - pattern: ".*\\d.*"
          patternMessage: {en: "The password must contain at least 1 digit"}
        - pattern: ".*[!@#$%^&*%].*"
          patternMessage: {en: "The password must contain at least 1 special character"}
        - pattern: ".*[A-Z].*"
          patternMessage: {en: "The password must contain at least 1 uppercase character"}
      passwordPoliciesMinimalMatchCount: 2
```