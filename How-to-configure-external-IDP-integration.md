# General overview
General IDP flow described in next diagram:

![](https://github.com/xm-online/xm-online/blob/vkirichenko-patch-1/assets/img/XM2-feature-idp-general-flow   !.png)

# Configuration
Main IDP configuration files should be placed in the following path::
* {tenant-root-folder}/idp-config-private.yml
* {tenant-root-folder}/webapp/public/idp-config-public.yml

Also additional IDP configuration can be found in files:
* {tenant-root-folder}/webapp/settings-public.yml
* {tenant-root-folder}/uaa/uaa.yml

## IDP client configuration

**idp-config-public.yml**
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
          features:
            state: false # https://auth0.com/docs/protocols/state-parameters ????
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

## xm-webapp configuration

## xm-uaa configuration

### User mapping

### xm-uaa lep's for user mapping

# IDP configuration exmaple

## Auth0

## Keycloak

## Google OAuth 2.0 

# Useful links
