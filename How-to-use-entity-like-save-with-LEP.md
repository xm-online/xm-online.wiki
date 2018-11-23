# How to use entity like save with LEP
Check that commons has version `xm_commons_version=1.2.13` or higher in gradle.properties

Assuming you already have service with @LogicExtensionPoint annotation

```java
@LogicExtensionPoint(value = "MyFirstLep")
public Object save(Object entity, String profile) {
    return null;
} 
```

Create KeyResolver component and specify parameter of the method wich will be used for logic customization
```java
package <ms-base-package>.lep.keyresolver;

import com.icthh.xm.commons.lep.AppendLepKeyResolver;
import com.icthh.xm.lep.api.LepManagerService;
import com.icthh.xm.lep.api.LepMethod;
import com.icthh.xm.lep.api.commons.SeparatorSegmentedLepKey;
import org.springframework.stereotype.Component;

@Component
public class MyKeyResolver extends AppendLepKeyResolver {

    @Override
    protected String[] getAppendSegments(SeparatorSegmentedLepKey baseKey,
                                         LepMethod method,
                                         LepManagerService managerService) {
        String profile = getRequiredParam(method, "profile", String.class);
        String translated = translateToLepConvention(profile);
        return new String[]{translated};
    }
}
```

profile - name of the parameter from method with @LogicExtensionPoint annotation 

Add resolver class to the lep annotation
```java
@LogicExtensionPoint(value = "MyFirstLep", resolver = MyKeyResolver.class)
```

Add groovy script with following name `MyFirstLep$$YOUR_PARAM_NAME$$tenant.groovy` to the
```
config-repository
    config
        tenants
            <name>
                <ms-name>
                    lep
                        service
                            MyFirstLep$$YOUR_PARAM_NAME$$tenant.groovy
```

where YOUR_PARAM_NAME value of the "profile" param  
