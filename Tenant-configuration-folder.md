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
│  │  ├──lifecycle
│  │  │  └──ChangeState$$around.groovy
│  │  ├──function
│  │  │  ├──Function$$GET_AVAILABLE_OFFERINGS$$tenant.groovy
│  │  │  └──Function$$ORDER_OFFERING$$tenant.groovy
│  │  │  └──FunctionWithXmEntity$$ACCOUNT$SUSPEND$$tenant.groovy
│  │  └──queue
│  │     └──system
│  │        ├──AcceptSystemEvent$$ACTIVATE_PROFILE$$around.groovy
│  │        └──AcceptSystemEvent$$CREATE_PROFILE$$around.groovy
│  └──xmentityspec.yml
├──webapp
│  └──settings-public.yml
├──timeline
│  └──timeline.yml
├──permissions.yml
└──roles.yml
```

* logins.yml
* uaa
  * emails
    * activationEmail.ftl
    * creationEmail.ftl
    * passwordResetEmail.ftl
    * socialRegistrationValidationEmail.ftl
    * tfaOtpEmail.ftl
* uaa.yml
* entity
  * lifecycle
    * ChangeState$$around.groovy
  * function
    * Function$$GET_AVAILABLE_OFFERINGS$$tenant.groovy
    * Function$$ORDER_OFFERING$$tenant.groovy
    * FunctionWithXmEntity$$ACCOUNT$SUSPEND$$tenant.groovy
  * queue
    * system
      * AcceptSystemEvent$$ACTIVATE_PROFILE$$around.groovy
      * AcceptSystemEvent$$CREATE_PROFILE$$around.groovy
  * xmentityspec.yml
* webapp
  * settings-public.yml
* timeline
  * timeline.yml
* permissions.yml
* roles.yml