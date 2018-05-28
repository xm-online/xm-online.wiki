# Tenant configuration folder

Here is the basic structure of the tenant configuration folder:
```bash
TENANTNAME
├──uaa
│  ├──logins.yml
│  ├──emails
│  │  └──en
│  │     ├──activationEmail.ftl
│  │     ├──creationEmail.ftl
│  │     ├──passwordResetEmail.ftl
│  │     ├──socialRegistrationValidationEmail.ftl
│  │     └──tfaOtpEmail.ftl
│  └──uaa.yml
├──entity
│  ├──lep
│  │  ├──service
│  │  │  ├──link
│  │  │  │  ├── Delete$$around.groovy
│  │  │  │  └── Save$$around.groovy
│  │  │  └──entity
│  │  │     ├── Delete$$around.groovy
│  │  │     ├── Save$$around.groovy
│  │  │     ├── Save$$<TYPE_KEY>$$around.groovy
│  │  │     └── FindOne$$around.groovy
│  │  │     
│  │  ├──lifecycle
│  │  │  ├──ChangeState$$around.groovy
│  │  │  └──chained
│  │  │     ├── ChangeState$$<TYPE_KEY>$$<FROM STATE>$$<TARGET STATE>$$around.groovy
│  │  │     ├── ChangeState$$<TYPE_KEY>$$<TARGET STATE>$$around.groovy
│  │  │     └── ChangeState$$<TYPE_KEY>$$around.groovy
│  │  ├──function
│  │  │  ├──Function$$GET_AVAILABLE_OFFERINGS$$tenant.groovy
│  │  │  ├──Function$$ORDER_OFFERING$$tenant.groovy
│  │  │  └──FunctionWithXmEntity$$ACCOUNT$SUSPEND$$tenant.groovy
│  │  └──queue
│  │     └──system
│  │        ├──AcceptSystemEvent$$ACTIVATE_PROFILE$$around.groovy
│  │        └──AcceptSystemEvent$$CREATE_PROFILE$$around.groovy
│  ├──search-templates.yml 
│  └──xmentityspec.yml
├──webapp
│  └──settings-public.yml
├──timeline
│  └──timeline.yml
├──permissions.yml
├──roles.yml
└──tenant-config.yml
```

* `logins.yml` - logins configuration file. It could be edited from the Configuration screen.
* `uaa` - folder with UAA configuration artifacts.
  * `emails` - folder with emails template. Each language should have own folder with templates.
    * `activationEmail.ftl` - email template with activation link.
      * [example](https://github.com/xm-online/xm-online/blob/master/assets/email-templates/activationEmail.ftl)
      * [preview](http://htmlpreview.github.io/?https://github.com/xm-online/xm-online/blob/master/assets/email-templates/activationEmail.ftl).
    * `creationEmail.ftl` - email template with activation confirmation.
      * [example](https://github.com/xm-online/xm-online/blob/master/assets/email-templates/creationEmail.ftl)
      * [preview](http://htmlpreview.github.io/?https://github.com/xm-online/xm-online/blob/master/assets/email-templates/creationEmail.ftl).
    * `passwordResetEmail.ftl` - email template with password reset link.
      * [example](https://github.com/xm-online/xm-online/blob/master/assets/email-templates/passwordResetEmail.ftl)
      * [preview](http://htmlpreview.github.io/?https://github.com/xm-online/xm-online/blob/master/assets/email-templates/passwordResetEmail.ftl)
    * `socialRegistrationValidationEmail.ftl` - email template with activation confirmation from social network.
      * [example](https://github.com/xm-online/xm-online/blob/master/assets/email-templates/socialRegistrationValidationEmail.ftl)
      * [preview](http://htmlpreview.github.io/?https://github.com/xm-online/xm-online/blob/master/assets/email-templates/socialRegistrationValidationEmail.ftl)
    * `tfaOtpEmail.ftl` - email template with one time password in 2FA case.
      * [example](https://github.com/xm-online/xm-online/blob/master/assets/email-templates/tfaOtpEmail.ftl)
      * [preview](http://htmlpreview.github.io/?https://github.com/xm-online/xm-online/blob/master/assets/email-templates/tfaOtpEmail.ftl)
  * `uaa.yml` - UAA configuration file. It could be edited from the Configuration screen.
* `entity` - folder with Entity microserivce configuration artifacts.
  * `lifecycle` - folder with LEP scripts to extend entity lifecycle logic.
    * `ChangeState$$around.groovy` - script to change XM entity lifecycel change. Available formats:
      * `ChangeState$$<TYPE_KEY>$$<FROM STATE>$$<TARGET STATE>$$around.groovy`
      * `ChangeState$$<TYPE_KEY>$$<TARGET STATE>$$around.groovy`
      * `ChangeState$$<TYPE_KEY>$$around.groovy`
  * `function` - folder with LEP scripts for functions.
    * `Function$$GET_AVAILABLE_OFFERINGS$$tenant.groovy` - script to get available offerings that could be used in the Available Offering widget.
      * [example](https://github.com/xm-online/xm-online/wiki/LEP---available-job-profiles)
    * `Function$$ORDER_OFFERING$$tenant.groovy` - script to order offering that could be used in the Available Offering widget.
      * [example](https://github.com/xm-online/xm-online/wiki/LEP---apply-job-profile)
    * `FunctionWithXmEntity$$ACCOUNT$SUSPEND$$tenant.groovy` - another script name example.
  * `queue` - folder with LEP scripts for processing event bus events.
    * `system` - main folder with LEP scripts for processing event bus events.
      * `AcceptSystemEvent$$ACTIVATE_PROFILE$$around.groovy` - script to process UAA account activation.
      * `AcceptSystemEvent$$CREATE_PROFILE$$around.groovy` - script to process UAA account creation.
  * `search-templates.yml` - search templates configuration to use search server queries by template id and parameters.
    * [file description](https://github.com/xm-online/xm-online/wiki/Configuration-file---search-templates.yml)
  * `xmentityspec.yml` - entities configuration file. It could be edited from the Configuration screen.
* `webapp` - folder with Webapp configuration artifacts.
  * `settings-public.yml` - GUI configuration file. It could be edited from the Configuration screen.
* `timeline` - folder with Timeline microservice configuration artifacts.
  * `timeline.yml` - time configuration file. It could be edited from the Configuration screen.
* `permissions.yml` - permissions configuration file.
* `roles.yml` - roles configuration file.
* `tenant-config.yml` - contains parameters for the tenant configuration and variables that could be used from the LEP.
  * [file description](https://github.com/xm-online/xm-online/wiki/Configuration-file---tenant-config.yml)