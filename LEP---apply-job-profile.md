# LEP - apply job profile

```groovy
import com.icthh.xm.commons.exceptions.BusinessException
import com.icthh.xm.ms.entity.domain.XmEntity
import com.icthh.xm.ms.entity.domain.Link

log = org.slf4j.LoggerFactory.getLogger(getClass());
entityService = lepContext.services.xmEntity;

log.info('Logins: {}', lepContext.authContext.getDetailsValue('logins'));
def slurper = new groovy.json.JsonSlurper();
def logins = slurper.parseText(lepContext.authContext.getDetailsValue('logins').orElse('[]'));
def email = null;
for (def userLogin: logins) {
    if (userLogin.typeKey.equals('LOGIN.EMAIL')) {
        email = userLogin.login;
    }
}
if (!email) {
    throw new BusinessException('Email not found');
}

// Create new application for the job profile
def offering = lepContext.inArgs?.functionInput?.xmEntity;

def applicationEntity = [
    key: email + '-' + offering.key,
    typeKey: 'APPLICATION',
    stateKey: 'TESTING-NEEDED',
    name: email + ' ' + offering.name,
    description: email + ' ' + offering.name,
    targets: [ 
        [
            name: email + '-' + offering.key,
            typeKey: 'JOB-PROFILE.FREELANCER-APPLICATION',
            target: [ 
                id: offering.id 
            ] as XmEntity
        ] as Link
    ]
] as XmEntity

log.info('applicationEntity: {}', applicationEntity);
log.info('targets: {}', applicationEntity.targets);

entityService.save(applicationEntity);

return [: ]
```
