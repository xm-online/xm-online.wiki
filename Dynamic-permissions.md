# General information

In some cases general permission for function call
* FUNCTION.CALL
* XMENTITY.FUNCTION.EXECUTE
provides not allowed for particular role functionality. 

In this case system allows identify exact functions by enabling *dynamic permission* feature.  

**NOTE:** this functionality is enabled for microservices `entity` only.

By default XM will not enable *dynamic permissions*

# Configuration

To enable *dynamic permissions* you need to create configuration file in `ms-config` according to name pattern:
```
/config/tenants/{tenantName}/tenant-config.yml
```

This file configures tenant related parameters and options. 

1. Add entity-functions -> dynamicPermissionCheckEnabled flag
```
baseUrl: http://tenantName.dev.xm-online.com.ua

# ... enabling entity functions feature for tenant
entity-functions:
    dynamicPermissionCheckEnabled: true
   
``` 

2. Add to custom-privileges.yml needed functions
```
entity-functions:
- key: "FUNCTION.CALL.DUMMY"
- key: "XMENTITY.FUNCTION.EXECUTE.DUMMY"
```

3. Update tenant configuration

4. Assign permission to role in UI administration/roles-management/role-management/RoleName by selection entity-functions MS

![](https://github.com/xm-online/xm-online/blob/master/assets/img/xm-dynamic-permission.png)