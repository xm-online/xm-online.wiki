Check that xm-ms-config has version version=2.0.22 or higher in gradle.properties

1. Enable externalization on environment.
```
application:
    env-config-externalization-enabled: false
```
2. [EnvConfigExternalization](https://github.com/xm-online/xm-ms-config/blob/master/src/main/java/com/icthh/xm/ms/configuration/service/processors/EnvConfigExternalization.java) will substitute value to memory representation.

3. Api on ms-config `/api/private/config_map` will return value after env variable substitution.
That's mean microservice on refresh will receive configs and leps with substituted value.

4 API `/api/config/**` and `/api/profile/**` return original value without substitution.

5. UI externalization
API `/api/profile/webapp/settings-private.yml`, `/api/profile/webapp/settings-public.yml` and `/api/profile/webapp/public/**` by default return original value, but can return processed value. To request processed value you need to add to `?processed=true` to query params.



