# How to create new XM microservice like project

## Generate JHipster microservice project
Note: clone `xm-uaa` project before start from the [https://github.com/xm-online/xm-uaa](https://github.com/xm-online/xm-uaa)

Update JHipster before use:
```bash
yarn global upgrade generator-jhipster
```
or
```bash
npm install -g generator-jhipster
```

Create microservice folder and go into it:
```
mkdir tmf-ms-communication && cd tmf-ms-communication
```

Run JHipster generator:
```bash
jhipster
```

Parameters:
* Base name example: `communication`
* Server port example: `8701` ([Ports reservation map](https://github.com/xm-online/xm-online/wiki/Ports-reservation-map))
* Package name example: `com.icthh.xm.tmf.ms.communication`
* Service discovery type: `consul`
* Authentication type: `uaa`
* UAA application folder: `../xm-uaa`
* Build tool: `gradle`
* Database type: relate to the project needs
* Native language: `en`
* Test frameworks: `gatling` + `cucumber`

## Change verifier key source for a token converter from `xm-uaa` to `xm-ms-config`
Add next dependency to build.gradle
```
compile "com.icthh.xm.commons:xm-commons-security:${xm_commons_version}"
```
and `xm_commons_version=1.2.11` or higher to gradle.properties

Delete next packages:
```
<base-package>.security.oauth2
<base-package>.config.oauth2
```
Add ConfigSignatureVerifierClient bean initialization to the `<base-package>.config.SecurityConfiguration`, remove unknown (red) imports and add missing ones.
```
    @Bean
    public ConfigSignatureVerifierClient configSignatureVerifierClient(@Qualifier("loadBalancedRestTemplate") RestTemplate restTemplate) {
        return new ConfigSignatureVerifierClient(oAuth2Properties, restTemplate);
    }
```

Remove ComponentScan annotation from App class `<base-package><YourApp>App.java`

Override oauth2 section in the application-dev.yml and application-prod.yml
```
oauth2:
    signature-verification:
         public-key-endpoint-uri: http://config/api/token_key
         #ttl for public keys to verify JWT tokens (in ms)
         ttl: 3600000
         #max. rate at which public keys will be fetched (in ms)
         public-key-refresh-rate-limit: 10000
    web-client-configuration:
        #keep in sync with UAA configuration
        client-id: web_app
        secret: changeit
```

## Change project banner
Change `banner.txt` file:
```

 Y88b   d88P 888b     d888    o                     888 d8b                   
  Y88b d88P  8888b   d8888   d8b                    888 Y8P                   
   Y88o88P   88888b.d88888  d888b                   888                       
    Y888P    888Y88888P888 d8P"Y8b .d88b.  88888b.  888 888 88888b.   .d88b.  
    d888b    888 Y888P 888        d88""88b 888 "88b 888 888 888 "88b d8P  Y8b 
   d88888b   888  Y8P  888        888  888 888  888 888 888 888  888 88888888 
  d88P Y88b  888   "   888        Y88..88P 888  888 888 888 888  888 Y8b.     
 d88P   Y88b 888       888         "Y88P"  888  888 888 888 888  888  "Y8888

:: XM^online  :: Running Spring Boot ${spring-boot.version} :: https://xm.icthh.com ::

```

## Gradle updates
* Change `rootProject.name = 'tmf-ms-communication'` in the file `settings.gradle`

### Add Checkstyle plugin
* Add `checkstyle.xml` in folder `qa` ([checkstyle.xml](https://github.com/xm-online/xm-online/blob/master/assets/qa/checkstyle.xml))
* Add Checkstlye into `build.gradle`

```groovy
...
apply plugin: 'checkstyle'
...
checkstyle {
    toolVersion = "7.6.1"
    ignoreFailures = true
    configFile = rootProject.file('./qa/checkstyle.xml')
}
```

### Add Spotbugs plugin
* Add Spotbugs into `build.gradle`

```groovy
...
plugins {
    ...
    id "com.github.spotbugs" version "1.6.3"
}
...
spotbugs {
    toolVersion = '3.1.3'
    ignoreFailures = true
}
```

### Add PMD plugin
* Add `pmd.xml` in folder `qa` ([pmd.xml](https://github.com/xm-online/xm-online/blob/master/assets/qa/pmd.xml))
* Add PMD into `build.gradle`

```groovy
...
apply plugin: 'pmd'
...
pmd {
    rulePriority = 3
    toolVersion = '5.5.4'
    ignoreFailures = true
    ruleSetFiles = files("./qa/pmd.xml")
}
```

## Push into the Git repository
Create a new repository project in GitLab or GitHub and then push source code into it:
```
git remote add origin https://github.com/xm-online/tmf-ms-communication.git
git push -u origin --all
git push -u origin --tags
```
Protect `master` branch:
* Require pull request reviews before merging
* Restrict who can push

## Enable HTML test report and logging in tests

Into `build.gradle` into `test` section:
```groovy
    ...
    reports.html.enabled = true
    testLogging {
        events = ["passed", "failed", "skipped", "standardOut", "standardError"]
        showStandardStreams = true
        exceptionFormat = 'full'
    }
```

## Configure use of Lombok
Lombok is an opensource project that reduces boilerplate code in the Java POJO's by using annotations in the class.

We can use Gradle to include Lombok in our project into `build.gradle` into `dependencies` section:
```groovy
    provided "org.projectlombok:lombok:${lombok_version}"
    apt "org.projectlombok:lombok:${lombok_version}"
```
and `lombok_version` into `gradle.properties` file:
```
lombok_version=1.18.2
```

## Configure use of XM like logging (optional)
We can use Gradle to include `xm-commons-logging` in our project into `build.gradle` into `dependencies` section:
```groovy
    compile "com.icthh.xm.commons:xm-commons-logging-web:${xm_commons_version}"
```

Application `scanBasePackages` should be extednd with `com.icthh.xm` package and auto configuration enabled:
```java
...
@SpringBootApplication(scanBasePackages = { "com.icthh.xm", "<application base package>" })
@EnableAutoConfiguration
...
```

Base package should be added into `application.yml` file and XM config should be disabled:
```yml
base-package: <application base package>
xm-config:
    enabled: false
```

And at the end, next files should be removed:
* `LoggingAspectConfiguration.java`
* `LoggingConfiguration.java`
* `LogsResource.java`
* `LogsResourceIntTest.java`

## Configure use of XM like permissions (optional)
Add next dependency to build.gradle
```groovy
compile("com.icthh.xm.commons:xm-commons-permission:${xm_commons_version}") {
     exclude group: 'org.projectlombok', module: 'lombok'
}
compile("com.icthh.xm.commons:xm-commons-ms-web:${xm_commons_version}") {
     exclude group: 'io.github.jhipster', module: 'jhipster'
}
```
and `xm_commons_version=1.2.11` or higher to the `gradle.properties`

Implement interface `com.icthh.xm.commons.permission.access.ResourceFactory`
```java
@Component
public class AppResourceFactory implements ResourceFactory {

    @Override
    public Object getResource(Object resourceId, String objectType) {
        return null;
    }
}
```

add next configuration to the `application.yml`
```yaml
xm-config:
    enabled: true
    xm-config-url: http://config
    kafka-config-topic: config_topic

application:
    kafka-system-topic: system_topic
    kafka-system-queue: system_queue
```

add next configuration to the `application-dev.yml` and `application-prod.yml`
```yaml
spring:
    kafka:
        bootstrap-servers: localhost:9093
```

Add properties to the `ApplicationProperties` in the `config` package.
```java
@Getter
@Setter
@ConfigurationProperties(prefix = "application", ignoreUnknownFields = false)
public class ApplicationProperties {

    private String kafkaSystemTopic;
    private String kafkaSystemQueue;
}
```
Create next configuration file
```
@Configuration
public class WebMvcConfiguration extends XmWebMvcConfigurerAdapter {

    protected WebMvcConfiguration(TenantInterceptor tenantInterceptor,
                                  XmLoggingInterceptor xmLoggingInterceptor) {
        super(tenantInterceptor, xmLoggingInterceptor);
    }

    @Override
    protected void xmAddInterceptors(final InterceptorRegistry registry) {
    }

    @Override
    protected void xmConfigurePathMatch(PathMatchConfigurer configurer) {

    }

    @Override
    protected List<String> getTenantIgnorePathPatterns() {
        return Collections.emptyList();
    }
}
```

## Configure use of XM Logic Extension Points (optional)
Add dependencies into to `build.gradle`
```groovy
compile "com.icthh.xm.commons:xm-commons-lep:${xm_commons_version}"
compile("com.icthh.xm.commons:xm-commons-ms-web:${xm_commons_version}") {
    exclude group: 'io.github.jhipster', module: 'jhipster'
}
```
and `xm_commons_version=1.2.11` or higher to `gradle.properties`

Create `LepConfiguration` class
```java
import com.icthh.xm.commons.lep.TenantScriptStorage;
import com.icthh.xm.commons.lep.spring.EnableLepServices;
import com.icthh.xm.commons.lep.spring.web.WebLepSpringConfiguration;

@Configuration
@EnableLepServices(basePackages = "your.base.package.with.services")
public class LepConfiguration extends WebLepSpringConfiguration {

    @Value("${application.lep.tenant-script-storage}")
    private TenantScriptStorage tenantScriptStorageType;

    public LepConfiguration(@Value("${spring.application.name}") String appName,
                            ApplicationEventPublisher eventPublisher,
                            ResourceLoader resourceLoader) {
        super(appName, eventPublisher, resourceLoader);
    }

    @Override
    protected TenantScriptStorage getTenantScriptStorageType() {
        return tenantScriptStorageType;
    }
}
```

Create or modify configuration class `WebMvcConfiguration`
```java
import com.icthh.xm.commons.lep.spring.web.LepInterceptor;
import com.icthh.xm.commons.web.spring.TenantInterceptor;
import com.icthh.xm.commons.web.spring.XmLoggingInterceptor;
import com.icthh.xm.commons.web.spring.config.XmWebMvcConfigurerAdapter;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.PathMatchConfigurer;

import java.util.Collections;
import java.util.List;

@Configuration
public class WebMvcConfiguration extends XmWebMvcConfigurerAdapter {

    private final LepInterceptor lepInterceptor;
    private final ApplicationProperties appProps;

    protected WebMvcConfiguration(LepInterceptor lepInterceptor,
                                  TenantInterceptor tenantInterceptor,
                                  XmLoggingInterceptor xmLoggingInterceptor,
                                  ApplicationProperties appProps) {
        super(tenantInterceptor, xmLoggingInterceptor);
        this.lepInterceptor = lepInterceptor;
        this.appProps = appProps;
    }

    @Override
    protected void xmAddInterceptors(final InterceptorRegistry registry) {
        registry.addInterceptor(lepInterceptor).addPathPatterns("/**");
    }

    @Override
    protected void xmConfigurePathMatch(PathMatchConfigurer configurer) {

    }

    @Override
    protected List<String> getTenantIgnorePathPatterns() {
        return appProps.getTenantIgnoredPathList();
    }
}
```
Add next configuration to the `application.yml`
```yaml
application:
    tenant-ignored-path-list: /swagger-resources/configuration/ui, /management/health, /oauth/token_key, /h2-console
    lep:
        tenant-script-storage: XM_MS_CONFIG
        lep-resource-path-pattern: /config/tenants/{tenantName}/entity/lep/resources/**/*
```
Add properties to the class `ApplicationProperties` in the `config` package
```java
@Getter
@Setter
@ConfigurationProperties(prefix = "application", ignoreUnknownFields = false)
public class ApplicationProperties {

    private final Lep lep = new Lep();

    private List<String> tenantIgnoredPathList = Collections.emptyList();

    @Getter
    @Setter
    public static class Lep {
        private TenantScriptStorage tenantScriptStorage;
        private String lepResourcePathPattern;
    }
}
```

## Configure XM timelines
Add dependencies into to `build.gradle`
```groovy
compile "com.icthh.xm.commons:xm-commons-timeline:${xm_commons_version}"
```
Add `timelinesEnabled = true` to `ApplicationProperties.java` and `application.yml`:

```java
public class ApplicationProperties {
    private boolean timelinesEnabled;
}
```
```yml
application:
    timelines-enabled: true
```


## Troubleshooting
### Issue with Katlin DSL to use OpenAPI generator

There is an issue with Katlin DSL to use OpenAPI generator in Gradle version 4.10.

**Solution:** 
Downgrade Gradle to version 4.9

```
./gradlew wrapper --gradle-version 4.9 --distribution-type all~
```

### Java 9+ caused exception by: java.lang.NoClassDefFoundError: javax.xml.bind.JAXBException
JDK 9 has deprecated `java.xml.bind` module and has removed from default classpath ([java.xml.bind-summary](https://docs.oracle.com/javase/9/docs/api/java.xml.bind-summary.html)).

Java has made a plan to remove the Java EE and CORBA modules from Java SE and the JDK after JDK 9 versions. In Java 9 they have only deprecated and have removed it from the classpath.

**Solution:**
We can use Gradle to include `javax.xml.bind` in our project into `build.gradle`
```groovy
    annotationProcessor "javax.xml.bind:jaxb-api:2.3.0"
    annotationProcessor "javax.annotation:javax.annotation-api:1.3.1"
    compile "com.sun.xml.bind:jaxb-impl:2.2.11"
    compile "com.sun.xml.bind:jaxb-core:2.2.11"
```
