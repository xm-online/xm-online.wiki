# Tenant configuration folder

Here is the basic suggested skeleton for your app repo that each of the starter templates conforms to:

```bash
|____uaa
| |____.DS_Store
| |____logins.yml
| |____emails
| | |____ru
| | | |____activationEmail.ftl
| | | |____passwordResetEmail.ftl
| | | |____creationEmail.ftl
| | | |____socialRegistrationValidationEmail.ftl
| | |____en
| | | |____activationEmail.ftl
| | | |____passwordResetEmail.ftl
| | | |____creationEmail.ftl
| | | |____socialRegistrationValidationEmail.ftl
| |____uaa.yml
|____entity
| |____lep
| | |____lifecycle
| | | |____ChangeState$$around.groovy
| | |____function
| | | |____FunctionWithXmEntity$$ACCOUNT$EXTRACT_LINKEDIN_PROFILE$$tenant.groovy
| | |____queue
| | | |____system
| | | | |____AcceptSystemEvent$$ACTIVATE_PROFILE$$around.groovy
| | | | |____AcceptSystemEvent$$CREATE_PROFILE$$around.groovy
| |____xmentityspec.yml
|____webapp
| |____settings-public.yml
|____permissions.yml
|____timeline
| |____timeline.yml
|____roles.yml
```