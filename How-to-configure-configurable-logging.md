# General information

Some tenants and microservices need to setup custom logging settings. 

For this purpose there is possibility to use configurable logging.

**NOTE:** 
You need to make sure that configurable logging is available on the microservice. 
You need to check if the `com.icthh.xm.commons: xm-commons-logging-configurable dependency` is added to the microservice file

# Configuration

To enable configurable logging you need to create configuration file in `ms-config` according to name pattern:
```
/config/tenants/{tenantName}/{msName}/logging.yml
```

There is `logging.yml` content example:
```yaml
service:
  - className: XmEntityServiceImpl
    methodName: findAll
    packageName:
    level: WARN
    logInput:
      details: true
      collectionAware: false
      includeParams:
        - privilegeKey
      excludeParams:
    logResult:
      resultDetails: true
      resultCollectionAware: true
api:
  - className: XmEntityResource
    methodName: getAllXmEntities
    packageName:
    level: WARN
    logInput:
      details: true
      collectionAware: false
      includeParams:
      excludeParams:
        - privilegeKey
    logResult:
      resultDetails: true
      resultCollectionAware: true
lep:
  - group: functions
    fileName: Function$$GENERATE_TENANT$$tenant.groovy
    level: WARN

``` 
where:
* `service` - xm services logging configuration section
    * `className` - className
    * `methodName` - methodName
    * `packageName` - packageName
    * `level` - log level (possible values: `OFF_LOG, TRACE, DEBUG, INFO, WARN, ERROR`)
    * `logInput` - log input section
        * `details` - If set prints method input parameters. Otherwise `#hidden#` string will be printed. Default: `true`
        * `collectionAware` -  In case input parameter object is a collection prints only size and type of it. Default: `false`
        * `includeParams` - List of input parameter names to be included to print. Has higher priority if set both with `excludeParams`. Default: not set
        * `excludeParams` - List of input parameter names to be excluded from printing.  Has lower priority if set both with `icludeParams`. Default: not set
    * `logResult` - log result section
        * `resultDetails` - If set prints method result. Default: `true`
        * `resultCollectionAware` -  In case result object is a collection prints only size and type of it. Default: `true`
* `api` - xm resources logging configuration section. Same as in the `services` section 
* `lep` - lep logging configuration section
    * `group` - lep group
    * `fileName` - lep fileName
    * `level` - log level (possible values: `OFF_LOG, TRACE, DEBUG, INFO, WARN, ERROR`)           