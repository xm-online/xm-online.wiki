# Content

* [General overview](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#general-overview)
* [Configuration](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#configuration)
    * [IDP client configuration](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#idp-client-configuration)
         * [idp-config-public.yml](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#idp-config-publicyml)
         * [idp-config-private.yml](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#idp-config-privateyml)
    * [xm-webapp configuration](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#xm-webapp-configuration)
    * [xm-uaa configuration](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#xm-uaa-configuration)
    * [nginx configuration](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#nginx-configuration)
* [IDP configuration example](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#idp-configuration-example)
    * [Auth0](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#auth0)
    * [Keycloak](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#keycloak)
    * [Google OAuth 2.0](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#google-oauth-20)
* [How to setup local xm-webapp with IDP support](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#how-to-setup-local-xm-webapp-with-idp-support)
* [Useful links](https://github.com/xm-online/xm-online/wiki/How-to-configure-external-IDP-integration#useful-links)

# General overview
General IDP flow described in the next diagram:

![](https://github.com/xm-online/xm-online/blob/master/assets/img/XM2-feature-idp-general-flow.png)

# Configuration
Main IDP configuration files should be placed in the following path:
* {tenant-root-folder}/idp-config-private.yml
* {tenant-root-folder}/webapp/public/idp-config-public.yml

Also additional IDP configuration can be found in files:
* {tenant-root-folder}/webapp/settings-public.yml
* {tenant-root-folder}/uaa/uaa.yml

## IDP client configuration

### **idp-config-public.yml**
```yml
idp:
  features:
    directLogin:
      enabled: true 
      defaultClientKey: TEST_IDP_CLIENT
    pkce: false
    stateful: false
    idpAccessTokenInclusion:
      enabled: true
      idpTokenHeader: Authorization
      xmTokenHeader: X-Authorization
  clients:
    - key: TEST_IDP_CLIENT
      name: test idp client
      clientId: <public-client-id>
      redirectUri: <webapp-ui-root>/callback/auth-complete
      icon:
        name: in
        class: btn-linked
        src: https://test.eu.auth0.com/icon.png
        style: <css-styles>
      openIdConfig:
        issuer: https://test.eu.auth0.com/
        authorizationEndpoint:
          uri: https://test.auth0.com/authorize
          responseType: code 
          additionalParams: 
            param2: param2-value
            param3: param3-value
        tokenEndpoint:
          uri: https://test.auth0.com/oauth/token
          grantType: authorization_code
        userinfoEndpoint:
          uri: https://test.eu.auth0.com/userinfo
          userNameAttributeName: email
        endSessionEndpoint:
          uri: https://test.auth0.com/logout
        jwksEndpoint:
          uri: https://test.auth0.com/.well-known/jwks.json
```
**Section `features`**
* `directLogin`
   * `enabled` - if "true" - web app login page will be skipped and IDP login page will be opened
   * `defaultClientKey` - IDP client key that will be used for authentification by default
* `pkce` - if "true" - enable Proof Key for Code Exchange. **Not implemented**
* `stateful` - if "true" - enable Stateful mode based on cookie. No access/id tokens are passed to web app. **Not implemented**
* `idpAccessTokenInclusion`
    * `enabled` - if "true" - IDP Id token will be returned in authorization response
    * `idpTokenHeader` - the http header name to which IDP token should be placed into
    * `xmTokenHeader` - the http header name to which XM token should be placed into

**Section `clients`**

Contains list of IDP clients

* `key` (**required**) - unique key of IDP client configuration
* `name` (**required**) - name of client configuration
* `clientId` (**required**) - IDP client ID
* `redirectUri` (**required**) - Callback url  which IDP should be redirected to after the successful authentication. For XM web app should be ended with http://tenant-domain/callback/auth-complete
* `icon` - configuration of client button on XM login page
  * `name` (**required**) - button title, first letter from "name" will be used as button name if other configuration is missing
  * `class` - css class that will be applied to icon button. Supports default values: btn-facebook, btn-linked, btn-google, btn-google-plus
  * `style` - css styles that will be applied to icon button
  * `src` - link to backgraound image of the button

**Section `clients.openIdConfig`**

Contains open id configuration of the IDP client

* `issuer` (**required**) - URL of IDP which issues the token. This URL is used for default claim validation.
* `authorizationEndpoint` (**required**) 
   * `uri` (**required**) - IDP authorization endpoint URI
* `tokenEndpoint` (**required**) 
   * `uri` (**required**) - IDP endpoint URI that is used  for getting an access token or a refresh token
   * `grantType` (**required**) - defines flows to get an access token. Possible values: authorization_code, implicit, refresh_token, client_credentials
* `userinfoEndpoint` (**required**) 
   * `uri` (**required**) - IDP endpoint URI that returns a user's profile
   * `userNameAttributeName` (**required**) - name of the claim that is used as user identity
* `endSessionEndpoint` (**required**) 
   * `uri` (**required**) - IDP endpoint URI that is used for user session termination
* `jwksEndpoint` (**required**) 
   * `uri` (**required**) - IDP JWKS endpoint URI. The JSON Web Key Set (JWKS) endpoint is a read-only endpoint that contains the public keys’ information in the JWKS format. The public keys are the counterpart of private keys which are used to sign the tokens.


### **idp-config-private.yml**
```yml
idp:
  clients:
    - key: TEST_IDP_CLIENT
      clientSecret: <client-secret>
      scope:
        - openid
        - profile
        - email
```
* `key` (**required**) - unique key of IDP client configuration
* `clientSecret` (**required**) - IDP client secret
* `scope` (**required**) - list of scopes that will be requested with token

## xm-webapp configuration

### **settings-public.yml**

For enabling support of IDP feature on XM web app next configuration should be placed to settings-public.yml configuration:

```yml
idp:
  enabled: true
```

## xm-uaa configuration

### User mapping

IDP user should be mapped to XM user. This can be done by specifying simple mapping in uaa.yml:

```yml
security:
  defaultUserRole: ROLE_USER
  defaultClientSecret: ******
  idp:
    defaultIdpClaimMapping:
      userIdentityAttribute: email
      userIdentityType: LOGIN.EMAIL
      firstNameAttribute: given_name
      lastNameAttribute: family_name
```
* `defaultUserRole` - default user role that will be assigned to user
* `userIdentityAttribute` - claim name that respose for user identification
* `userIdentityType` - XM login type
* `firstNameAttribute` - claim name that respond for user first name
* `lastNameAttribute` - claim name that respond for user last name

**!!!Attention!!!**
defaultClientSecret - should be defined


Also default client **internal** should be created with role ROLE_ANONYMOUS (with permission that allow new user registration)

### xm-uaa LEP's for user mapping

Extanded user mapping can be done in the next LEP's in xm-uaa microservice. All IDP related LEP's should be saved with the next path: 

`<teant-folder>/uaa/lep/security/idp`

**MapIdpIdTokenToIdentity$$around.groovy**

LEP can be used for additional logic of user identity extracting

LEP input parameter:
* `idpOAuth2IdToken` - class org.springframework.security.oauth2.common.OAuth2AccessToken

LEP output parameter:
* String - user identity

Example:
```groovy
import groovy.transform.Field
import org.springframework.security.oauth2.common.OAuth2AccessToken
import org.slf4j.LoggerFactory
import org.slf4j.Logger

@Field Logger log = LoggerFactory.getLogger(getClass())
OAuth2AccessToken idpOAuth2IdToken = lepContext.inArgs.idpOAuth2IdToken

String userIdentity = idpOAuth2IdToken.getAdditionalInformation()
                                          .get('userIdentityAttribute') as String
log.info('Extracted user identity: {}', userIdentity)

return userIdentity
```


**ValidateIdpIdToken$$around.groovy**

LEP can be used for additional logic of IDP ID token validtion

LEP input parameter:
* `idpOAuth2IdToken` - class org.springframework.security.oauth2.common.OAuth2AccessToken

LEP output parameter:
* Exception in case of validation error

Example:
```groovy
import groovy.transform.Field
import org.springframework.security.oauth2.common.OAuth2AccessToken
import org.slf4j.LoggerFactory
import org.slf4j.Logger

@Field Logger log = LoggerFactory.getLogger(getClass())
OAuth2AccessToken idpOAuth2IdToken = lepContext.inArgs.idpOAuth2IdToken

log.info('Additional logic for ID token validation user identity')

return lepContext.lep.proceed(lepContext.lep.getMethodArgValues())

```


**MapIdpIdTokenToXmUser$$around.groovy**

LEP can be used for additional logic of IDP ID token mapping to XM user

LEP input parameter:
* `userIdentity` - user identity

LEP output parameter:
* `user` - com.icthh.xm.uaa.domain.User - created XM user

Example:
```groovy
import groovy.transform.Field
import org.slf4j.LoggerFactory
import org.slf4j.Logger

@Field Logger log = LoggerFactory.getLogger(getClass())
String userIdentity = lepContext.inArgs.userIdentity

log.info("User identity:{}", userIdentity)

return lepContext.lep.proceed(lepContext.lep.getMethodArgValues())
```

**MapIdpIdTokenToRole$$around.groovy**

LEP can be used for additional logic of IDP ID token mapping to XM role

LEP input parameter:
* `userIdentity` - user identity
* `idpOAuth2IdToken` - class org.springframework.security.oauth2.common.OAuth2AccessToken

LEP output parameter:
* `String` - Mapped XM user role

Example:
```groovy
import groovy.transform.Field
import org.springframework.security.oauth2.common.OAuth2AccessToken
import org.slf4j.LoggerFactory
import org.slf4j.Logger

@Field Logger log = LoggerFactory.getLogger(getClass())
String userIdentity = lepContext.inArgs.userIdentity
OAuth2AccessToken idpOAuth2IdToken = lepContext.inArgs.idpOAuth2IdToken

log.info("User identity for role mapping:{}", userIdentity)

return lepContext.lep.proceed(lepContext.lep.getMethodArgValues())
```


## Nginx configuration

Add next pathes to nginx configuration:

```
- path: /oauth2/authorization
  backend:
    serviceName: gate-app
    servicePort: 8080

- path: /login/oauth2
  backend:
    serviceName: gate-app
    servicePort: 8080
```


# IDP configuration example

## Auth0

Auth0 client public configuration example:
``` yaml
key: Auth0
name: Auth0 idp
clientId: I4h5vnAEDwXAnkpun2b9mq3bywHsp71w
redirectUri: http://localhost:4200/callback/auth-complete
openIdConfig:
  issuer: https://unit-test.eu.auth0.com/
  authorizationEndpoint:
    uri: https://unit-test.eu.auth0.com/authorize
    responseType: code # code, token
  tokenEndpoint:
    uri: https://unit-test.eu.auth0.com/oauth/token
    grantType: authorization_code
  userinfoEndpoint:
    uri: https://unit-test.eu.auth0.com/userinfo
    userNameAttributeName: email
  endSessionEndpoint:
    uri: https://unit-test.eu.auth0.com/logout
  jwksEndpoint:
    uri: https://unit-test.eu.auth0.com/.well-known/jwks.json
```

Auth0 client private configuration example:
``` yaml
key: Auth0
clientSecret: ie-nbK0HpXH1eja5zxn14gINYg8IF_G0jXjJL0xL85awQeLxbCQnR_yaUX-T4WOX
scope:
  - openid
  - profile
  - email
```
more details see in https://auth0.com/docs/flows#authorization-code-flow

## Keycloak

Keycloak configuration steps for local development with Docker:

docker run -p 127.0.0.1:9090:8080 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin quay.io/keycloak/keycloak:12.0.2
where 9090 - localhost port, 8080 - keycloack default listening port.

Creds for login:
- login: admin
- password: admin
2. https://www.baeldung.com/postman-keycloak-endpoints
User creation: see paragraphs 3.2 - 3.4
3. Keycloack client configuration for Authorization code flow: https://www.appsdeveloperblog.com/keycloak-authorization-code-grant-example/#:~:text=You%20create%20OAuth%20clients%20in,response_type%20(OAuth%20Response%20Type).&text=The%20authorization%20server%20includes%20this,agent%20back%20to%20the%20client.

Important: keycloack client userInfo endpoint response shouldn't be signed.

Keyloack client public configuration example:
``` yaml
key: Keyloack
name: Keyloack idp
clientId: KeycloackRealm-realm
redirectUri: http://localhost:4200/callback/auth-complete
openIdConfig:
  issuer: http://localhost:9090/auth/realms/master
  authorizationEndpoint:
    uri: http://localhost:9090/auth/realms/master/protocol/openid-connect/auth
    responseType: code # code, token
  tokenEndpoint:
    uri: http://localhost:9090/auth/realms/master/protocol/openid-connect/token
    grantType: authorization_code
  userinfoEndpoint:
    uri: http://localhost:9090/auth/realms/master/protocol/openid-connect/userinfo
    userNameAttributeName: email
  endSessionEndpoint:
    uri: http://localhost:9090/auth/realms/master/protocol/openid-connect/logout
  jwksEndpoint:
    uri: http://localhost:9090/auth/realms/master/protocol/openid-connect/certs
```
Keyloack client private configuration example:
``` yaml
key: Keyloack
clientSecret: 7ba30cac-ed30-43e2-817d-c2509da9d0f0
scope:
  - openid
  - profile
  - email
```
## Google OAuth 2.0 

To configure test env in Google OAuth2:
* Create a project in https://console.developers.google.com/
* OAuth consent screen creation error: https://stackoverflow.com/questions/63948396/issue-when-trying-to-register-an-app-for-consent-screen-in-google-oauth.
* Create project using https://console.firebase.google.com/ and use project name from step 1.
* https://console.firebase.google.com/ > select Cog > Project Settings > General tab > Support Email.
* Add some email. It would be needed in Google OAuth2 OAuth consent screen instantiation process (can be found in link like that https://console.developers.google.com/apis/credentials/consent?project=autonomous-yeti-303811).

After the steps above will be executed mandatory for testing Google Service Account, Web-client, will be automatically created.

Necessary client credentials could be found in "Project name" -> Credentials -> OAuth 2.0 Client IDs section.

Useful links:
* https://accounts.google.com/.well-known/openid-configuration
* https://jingsblog.com/2018/12/03/connect-your-jupyter-notebook-to-google-spread-sheet/
* https://accounts.google.com/.well-known/openid-configuration


Google client public configuration example:
``` yaml
key: Google
name: Google idp
clientId: 59453594498-11jv8ih9v85jkim8ed2m1256qd31mc7q.apps.googleusercontent.com
redirectUri: http://localhost:4200/callback/auth-complete
openIdConfig:
  issuer: https://accounts.google.com
  authorizationEndpoint:
    uri: https://accounts.google.com/o/oauth2/auth
    responseType: code # code, token
  tokenEndpoint:
    uri: https://oauth2.googleapis.com/token
    grantType: authorization_code
  userinfoEndpoint:
    uri: https://accounts.google.com/o/oauth2/auth/userinfo
    userNameAttributeName: email
  endSessionEndpoint:
    uri: https://accounts.google.com/logout
  jwksEndpoint:
    uri: https://www.googleapis.com/oauth2/v3/certs
```
Google client private configuration example:
``` yaml
key: Goole
clientSecret: 7basd0cac-easdd30-43e2-1238d-c25sf0da9d0f0
scope:
  - openid
  - profile
  - email
```

# How to setup local xm-webapp with IDP support
XM WEB-APP local development with subdomains

![](https://github.com/xm-online/xm-online/blob/master/assets/img/XM_FE_localdev_with_subdomain_v0.2.png)

### 1. Setup local sub domain

Add record to /etc/hosts
``` 
127.0.0.1       local.xm.dev.com
```

### 2. Run haproxy docker

```
git clone https://gitlab.jbs.com.ua/jbs/haproxy.git
docker build -t gcr.jbs.com.ua/jbs/haproxy .
docker run -ti --net host --rm gcr.jbs.com.ua/jbs/haproxy 
```

### 3. Create local.proxy.conf.js file

Create file local.proxy.conf.js in the root of xm-webapp folder
```js 
const PROXY_CONFIG = [
    {
        context: ['/xm-api', '/oauth2'],
        pathRewrite: {
            ['^/xm-api']: '',
        },
        target: "https://xm.dev.com",
        secure: false,
        changeOrigin: true,
        logLevel: "debug",
        followRedirects: false,
        bypass: (req, res, proxyOptions) => {
            req.headers.Host = req.hostname
        }
    },
];

module.exports = PROXY_CONFIG;
```

Where **target** - host of XM backend

### 4. Create environment.idp.ts file

Create file **environment.idp.ts** by the following path: **xm-webapp/src/environments**
```js 
import * as npmPackage from '.././../package.json';
import { IEnvironment } from './models';

export const environment: IEnvironment = {
    environment: 'idp',
    notFoundUrl: '/accessdenied',
    serverApiUrl: '/xm-api',
    version: npmPackage.version,
    release: npmPackage.release,
    production: false,
    idpClientKey: 'DEV_IDP_XM_UI',
    idpServerApiUrl: 'https://local.xm.dev.com',
};

```
Where:
* **idpClientKey** - client key that will be used for development 
* **idpServerApiUrl** - local development host

### 4. Known issues with self signed certificates and browser access to local development host


4.1 **Chrome and NET::ERR_CERT_AUTHORITY_INVALID**

... The local.xm.dev.com website uses the HSTS mechanism ...

How to fix:
* Open in chrome next page: **chrome://net-internals/#hsts**
* Scroll down to "**Delete domain security**" policies section and delete domain: xm.dev.com (without "**local**" sub domain)
* Reload https://local.xm.dev.com page and click Details -> Proceed


4.2 **Chrome and some request that was blocked as insecure**

How to fix:
* Open site settings: To the left of the web address, click the icon you see: Lock , Info , or Dangerous. Click Site settings.
* Change a permission setting: **Incecure content: Allow**

### 5. Run web-app with idp-dev profile

```
npm run dev-idp
```



# Useful links
* [RFC 7636: Proof Key for Code Exchange](https://oauth.net/2/pkce/)
* [Authorization Code Flow with Proof Key for Code Exchange (PKCE)](https://auth0.com/docs/flows/authorization-code-flow-with-proof-key-for-code-exchange-pkce)
* [Authorization endpoint](https://auth0.com/docs/protocols/protocol-oauth2#authorization-endpoint)
* [Grant types](https://auth0.com/docs/protocols/protocol-oauth2#grant-types)
* [Authentication and Authorization Flows](https://auth0.com/docs/flows)
* [JSON Web Token Claims](https://auth0.com/docs/tokens/json-web-tokens/json-web-token-claims)