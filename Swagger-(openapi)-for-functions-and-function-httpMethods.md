### Swagger endpoint and how it works
Open api specification of functions available at `/entity/api/functions/api-docs` endpoint.
This endpoint return openapi specification as json, that contains:

- Base information (version, description, license, etc) \
This information can be configured (see later). By default, it`s:
```yaml
info:
  version: 0.0.1
  title: XM Entity functions api
``` 
- Tags
- Servers\
  This information can be configured (see later). By default, it`s:
```yaml
servers:
  url: <current url from x-domain header>
``` 
- Paths and components\
Endpoint read entity specification for current tenant,
transform inputSpec 
- Security\
Preconfigured client and password authorization.
For anonymous function authorization is empty.

### Configuration
Configuration file have to located at next location:
`/config/tenants/{tenantKey}/entity/swagger.yml`
With next structure:
```yaml
# swagger spec definition will override default
info:
  version: string
  title: string
  description: string
  termsOfService: string
  contact:
    name: string
    url: string
    email: string
  license:
    name: string
    url: string
    identifier: string
servers:  
  - url: string
    description: string    
tags:
  - name: string
    description: string

# by default all functions included to swagger specification
# Next rules can be used to specify which functions will be included
  
# Is rules specifies, then to result will be included 
# ONLY function that match at least one include rule 
# and don't match any of exclude rules

includeTags: # list of functions tags
excludeTags: # list of functions tags

includePathPatterns: # list of regexp that check path from function specification
excludePathPatterns: # list of regexp that check path from function specification
includeKeyPatterns: # list of regexp that check key from function specification
excludeKeyPatterns: # list of regexp that check key from function specification


```

By default all functions included to swagger specification.
Rules in configuration can be used to specify which functions will be included.
<br>
Is rules specifies, then to result will be included
ONLY function that match at least one include rule
and don't match any of exclude rules.

You can specify function tags in function specification:
```yaml
- key: in/package/FUNCTION
  name: { en: "Function" }  
  tags:
  - internal
  - admin 
```

### Restrict call by httpMethods
Property `httpMethods` restrict with http methods can be used to call function.

Example:
```yaml
- key: in/package/FUNCTION
  name: { en: "Function" }  
  httpMethods:
  - POST_URLENCODED
  - GET 
```
In this case will be allowed only GET and POST with application/x-www-form-urlencoded Content-Type.
<br>
When httpMethods empty, then all supported httpMethods allowed.

Supported methods: GET, POST, POST_URLENCODED, PUT, PATCH, DELETE.

_Note: functions withEntityId support only POST and GET methods_
<br>
_Note 2: anonymous functions support only  GET, POST, POST_URLENCODED methods_
<br>
_Note 3: When called POST_URLENCODED lepContext.inArgs.httpMethod will have value POST.
This is backwards compatibility limitation_

### Multiply functions by same path
Multiply functions with **different key** and **different httpMethods**
can be used with same path. 
For example:
```yaml
- key: UPDATE_ORDER
  path: /v1/orders/{orderId}
  httpMethods: ["PUT"]
- key: DELETE_ORDER
  path: /v1/orders/{orderId}
  httpMethods: ["DELETE"]
```

In this case 
when use make PUT for /v1/orders/{orderId}, then UPDATE_ORDER will be invoked.
<br>
When use make DELETE for /v1/orders/{orderId}, then DELETE_ORDER will be invoked.


### Configure UI for swagger

Add create dashboard and add widget @xm-ngx/administration/docs
Put next configuration:

```json
{
  "swaggerResources": [{
    "location": "entity/api/functions/api-docs",
    "swaggerVersion": "3.0.3"
  }]
}
```