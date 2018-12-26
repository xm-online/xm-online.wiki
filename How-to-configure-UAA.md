# How to configure UAA
## Root element and types

The UAA configuration file starts with the `---` and then contains different configuration elements:
```yaml
---
...
...
```

# LDAP integration configuration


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
