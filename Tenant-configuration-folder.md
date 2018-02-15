# Tenant configuration folder

Here is the basic structure of the tenant configuration folder:
```bash
TENANTNAME
├──uaa
│  ├──logins.yml
│  ├──emails
│  │  └──en
│  │     ├──activationEmail.ftl
│  │     ├──passwordResetEmail.ftl
│  │     ├──creationEmail.ftl
│  │     └──socialRegistrationValidationEmail.ftl
│  └──uaa.yml
├──entity
│  ├──lep
│  │  ├──lifecycle
│  │  │  └──ChangeState$$around.groovy
│  │  ├──function
│  │  │  └──FunctionWithXmEntity$$ACCOUNT$EXTRACT_LINKEDIN_PROFILE$$tenant.groovy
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