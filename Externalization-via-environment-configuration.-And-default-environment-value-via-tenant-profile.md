Check that xm-ms-config has version version=2.0.24 or higher in gradle.properties

## Enable feature

1. (DON'T DO THIS after 2.0.32) Enable externalization on environment.
```
application:
    env-config-externalization-enabled: true
```


2. [EnvConfigExternalization](https://github.com/xm-online/xm-ms-config/blob/master/src/main/java/com/icthh/xm/ms/configuration/service/processors/EnvConfigExternalization.java) will substitute value to memory representation.

3. Api on ms-config `/api/private/config_map` will return value after env variable substitution.
That's mean microservice on refresh will receive configs and leps with substituted value.

4. API `/api/config/**` and `/api/profile/**` return original value without substitution.

5. UI externalization.  
API `/api/profile/webapp/settings-private.yml`, `/api/profile/webapp/settings-public.yml` and `/api/profile/webapp/public/**` by default return original value, but can return processed value. To request processed value you need to add to `?processed=true` to query params.


## Two ways to specify default value of env variable.

1. Provided by StrSubstitutor bash syntax `:-`. Example: `${environment.undefined_variable:-defaultValue}`
 [details](https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/text/StrSubstitutor.html)

2. Put default value of environment variable to `/config/tenants/{tenantName}/tenant-profile.yml`.

Example:
```
---
environment:
  variableFromFile: VALUE_FROM_FILE
```

Variable can be overrided by environment variable with same name (in this case it's `variableFromFile`).

### Examples of externalization

Origin:
```
Some text,
and in this text ${variable}
but substituted will be only ${environment.variable}
because that started with environment.
${environment.variableThatNotDefined}
${environment.variableThatNotDefinedWithDefault:-DEFAULT_VALUE}
${environment.variableThatDefined}
${environment.variableFromFile}
```

System envs: 
```
SET variableThatDefined=ENV_DEF_VALUE
SET variable=ENV_VALUE
```

Processed:
```
Some text,
and in this text ${variable}
but substituted will be only ENV_VALUE
because that started with environment.
${environment.variableThatNotDefined}
DEFAULT_VALUE
ENV_DEF_VALUE
VALUE_FROM_FILE
```