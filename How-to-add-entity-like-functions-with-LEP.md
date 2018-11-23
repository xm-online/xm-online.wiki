## How to add entity like functions with LEP

Check that commons has version `xm_commons_version=1.2.14` or higher in gradle.properties

Add next configuration to the `<ms-base-package>.config.LepConfiguration.java`
```java
import com.icthh.xm.commons.lep.FunctionLepKeyResolver;

...

@Bean
public FunctionLepKeyResolver functionLepKeyResolver() {
    return new FunctionLepKeyResolver();
}
```

Create service interface for functions 
```java
package <ms-base-package>.service;

import com.icthh.xm.commons.lep.FunctionLepKeyResolver;
import com.icthh.xm.commons.lep.LogicExtensionPoint;
import com.icthh.xm.commons.lep.spring.LepService;

import java.util.Map;

@LepService(group = "function")
public interface FunctionService {

    @LogicExtensionPoint(value = "Function", resolver = FunctionLepKeyResolver.class)
    Map<String, Object> execute(String functionKey, Map<String, Object> functionInput);
}
```


Create resource for functions
```java
package <ms-base-package>.web.rest;

import com.icthh.xm.ms.otp.service.FunctionService;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
@RequestMapping("/api")
public class FunctionResource {

    private final FunctionService functionService;

    public FunctionResource(FunctionService functionService) {
        this.functionService = functionService;
    }

    @PostMapping("/functions/{functionKey:.+}")
    @PreAuthorize("hasPermission({'functionKey': #functionKey}, 'FUNCTION.CALL')")
    public ResponseEntity<Object> callFunction(@PathVariable("functionKey") String functionKey,
                                               @RequestBody(required = false) Map<String, Object> functionInput) {
        Map<String, Object> result = functionService.execute(functionKey, functionInput);
        return ResponseEntity.ok(result);
    }
}
```

Add groovy script with following name `Function$$YOUR_FUNCTON_KEY$$tenant.groovy` to the
```
config-repository
    config
        tenants
            <name>
                <ms-name>
                    lep
                        function
                            Function$$YOUR_FUNCTON_KEY$$tenant.groovy
```

Hello world function
```groovy
functionInput = lepContext.inArgs.functionInput

return ["test": "Hello world!!!"]
```
