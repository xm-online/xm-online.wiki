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
mkdir <new-ms-name> && cd <new-ms-name>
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
and `xm_commons_version=2.1.6` or higher to gradle.properties

Delete next packages:
```
<base-package>.security.oauth2
<base-package>.config.oauth2
```
Add ConfigSignatureVerifierClient bean initialization to the `<base-package>.config.SecurityConfiguration`, remove unknown (red) imports and add missing ones.
```
    @Bean
    public ConfigSignatureVerifierClient configSignatureVerifierClient(
        @Qualifier("loadBalancedRestTemplate") RestTemplate restTemplate) {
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

:: XM^online  :: Running version ${application.version} :: Running Spring Boot ${spring-boot.version} :: https://xm.icthh.com ::

```

## Gradle updates
* Change `rootProject.name = '<new-ms-name>'` in the file `settings.gradle`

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
* `LogsResourceIntTest.java`
* `LogsResource.java`

If you want to use configurable logging, you can use Gradle to include `xm-commons-logging-configurable` in our project into `build.gradle` into `dependencies` section:

```groovy
    compile "com.icthh.xm.commons:xm-commons-logging-configurable:${xm_commons_version}"
```

## Push into the Git repository
Create a new repository project in GitLab or GitHub and then push source code into it:
```
git remote add origin https://github.com/xm-online/<new-ms-name>.git
git push -u origin --all
git push -u origin --tags
```
Protect `master` branch:
* Require pull request reviews before merging
* Restrict who can push

## Configure use of XM like permissions (optional)
Add next dependency to build.gradle
```groovy
compile "com.icthh.xm.commons:xm-commons-permission:${xm_commons_version}"
compile "com.icthh.xm.commons:xm-commons-ms-web:${xm_commons_version}"
```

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
    kafka-enabled: true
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

    private boolean kafkaEnabled;
    private String kafkaSystemTopic;
    private String kafkaSystemQueue;
}
```
Create next configuration file
```java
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
and next implement application event listeners interface

```java
@Component
@RequiredArgsConstructor
@Slf4j
@SuppressWarnings("unused")
public class ApplicationStartup implements ApplicationListener<ApplicationReadyEvent> {

    private final ApplicationProperties applicationProperties;
    private final PrivilegeInspector privilegeInspector;
    
    @Override
    public void onApplicationEvent(ApplicationReadyEvent event) {
        if (applicationProperties.isKafkaEnabled()) {
            privilegeInspector.readPrivileges(MdcUtils.getRid());
        } else {
            log.warn("WARNING! Privileges inspection is disabled by "
                + "configuration parameter 'application.kafka-enabled'");
        }
    }
}
```
**Modify application tests according to the** [test adaptation section](https://github.com/xm-online/xm-online/wiki/How-to-create-new-XM-microservice-like-project#test-adaptation)

## Configure use of XM Logic Extension Points (optional)
Add dependencies into to `build.gradle`
```groovy
compile "com.icthh.xm.commons:xm-commons-lep:${xm_commons_version}"
compile "com.icthh.xm.commons:xm-commons-ms-web:${xm_commons_version}"
```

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
package <base.package.config>;

import com.icthh.xm.commons.lep.spring.web.LepInterceptor;
import com.icthh.xm.commons.web.spring.TenantInterceptor;
import com.icthh.xm.commons.web.spring.XmLoggingInterceptor;
import com.icthh.xm.commons.web.spring.config.XmWebMvcConfigurerAdapter;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.PathMatchConfigurer;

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

### Configure Lep context (optional)

This context is used to provide access to LEP scripts to invoke application services.

Create XmMsLepProcessingApplicationListener.java:
```java
package <base.package.lep>;

import com.icthh.xm.commons.config.client.service.TenantConfigService;
import com.icthh.xm.commons.lep.commons.CommonsExecutor;
import com.icthh.xm.commons.lep.commons.CommonsService;
import com.icthh.xm.commons.lep.spring.SpringLepProcessingApplicationListener;
import com.icthh.xm.commons.permission.service.PermissionCheckService;
import com.icthh.xm.lep.api.ScopedContext;
import lombok.RequiredArgsConstructor;
import org.springframework.web.client.RestTemplate;

import java.util.HashMap;
import java.util.Map;

import static com.icthh.xm.tmf.ms.communication.lep.LepXmAccountMsConstants.*;

/**
 * The {@link XmMsLepProcessingApplicationListener} class.
 */
@RequiredArgsConstructor
public class XmMsLepProcessingApplicationListener extends SpringLepProcessingApplicationListener {


    private final TenantConfigService tenantConfigService;

    private final RestTemplate restTemplate;

    private final CommonsService commonsService;
    private final PermissionCheckService permissionCheckService;


    @Override
    protected void bindExecutionContext(ScopedContext executionContext) {
        // services
        Map<String, Object> services = new HashMap<>();
        services.put(BINDING_SUB_KEY_SERVICE_TENANT_CONFIG_SERVICE, tenantConfigService);
        services.put(BINDING_SUB_KEY_PERMISSION_SERVICE, permissionCheckService);

        executionContext.setValue(BINDING_KEY_COMMONS, new CommonsExecutor(commonsService));
        executionContext.setValue(BINDING_KEY_SERVICES, services);

        // templates
        Map<String, Object> templates = new HashMap<>();
        templates.put(BINDING_SUB_KEY_TEMPLATE_REST, restTemplate);

        executionContext.setValue(BINDING_KEY_TEMPLATES, templates);
    }

}
```

LepXmAccountMsConstants
```java
package <base.package.lep>;

/**
 * The {@link LepXmAccountMsConstants} class.
 */
public final class LepXmAccountMsConstants {

    public static final String BINDING_KEY_COMMONS = "commons";
    public static final String BINDING_KEY_SERVICES = "services";
    public static final String BINDING_SUB_KEY_SERVICE_TENANT_CONFIG_SERVICE = "tenantConfigService";
    public static final String BINDING_SUB_KEY_PERMISSION_SERVICE = "permissionService";
    public static final String BINDING_KEY_TEMPLATES = "templates";
    public static final String BINDING_SUB_KEY_TEMPLATE_REST = "rest";

    private LepXmAccountMsConstants() {
        throw new UnsupportedOperationException("Prevent creation for constructor utils class");
    }

}
```
LepAppEventListenerConfiguration
```java
package <base.package.config>;

import com.icthh.xm.commons.config.client.service.TenantConfigService;
import com.icthh.xm.commons.lep.commons.CommonsService;
import com.icthh.xm.commons.permission.service.PermissionCheckService;
import com.icthh.xm.tmf.ms.communication.lep.XmMsLepProcessingApplicationListener;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

/**
 * The {@link LepAppEventListenerConfiguration} class.
 */
@Configuration
public class LepAppEventListenerConfiguration {

    @Bean
    XmMsLepProcessingApplicationListener buildLepProcessingApplicationListener(
        TenantConfigService tenantConfigService,
        @Qualifier("loadBalancedRestTemplate") RestTemplate restTemplate,
        CommonsService commonsService,
        PermissionCheckService permissionCheckService) {

        return new XmMsLepProcessingApplicationListener(
            tenantConfigService,
            restTemplate,
            commonsService,
            permissionCheckService);
    }

}
```
**Modify application tests according to the** [test adaptation section](https://github.com/xm-online/xm-online/wiki/How-to-create-new-XM-microservice-like-project#test-adaptation)

### Lep Context population guidelines

Xm^online is a multi tenant system and there are a lot of LEPs created for tenants in a different environments.
Exposing components that disclosures internal implementation details to LEP context in essence may cause tight coupling between written LEPs and XM core. It leads to the problems with upgrading XM core underlying libraries.

To avoid such problems it is highly suggested to follow next rules where possible:
1. By design it is allowed to expose application's Service layer classes to the Lep context.
1. It is preferable to expose Services as an interface rather then a class implementation.
1. Avoid exposing Resource classes to Lep Context
1. Avoid exposing classes from external libraries to Lep context. 
   In case you need to do it then wrap external class or classes with Service, extract interface and expose this interface to Lep context.
1. Try to keep a number of classes exposed to Lep Context as minimum as possible.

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

## Configure XM metrics
Add dependencies into to `build.gradle`
```groovy
compile "com.icthh.xm.commons:xm-commons-metric:${xm_commons_version}"
```

Delete class
``` 
<base-package>.config.MetricsConfiguration
```

If you need metrics for HikariDataSource create next class:
```java
package <base-package>.config;

import com.codahale.metrics.MetricRegistry;
import com.ryantenney.metrics.spring.config.annotation.EnableMetrics;
import com.ryantenney.metrics.spring.config.annotation.MetricsConfigurerAdapter;
import com.zaxxer.hikari.HikariDataSource;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;

import javax.annotation.PostConstruct;

@Configuration
@EnableMetrics(proxyTargetClass = true)
public class AppMetricsConfiguration extends MetricsConfigurerAdapter {

    private final Logger log = LoggerFactory.getLogger(AppMetricsConfiguration.class);

    private final MetricRegistry metricRegistry;

    private HikariDataSource hikariDataSource;

    public AppMetricsConfiguration(MetricRegistry metricRegistry) {
        this.metricRegistry = metricRegistry;
    }

    @Autowired(required = false)
    public void setHikariDataSource(HikariDataSource hikariDataSource) {
        this.hikariDataSource = hikariDataSource;
    }

    @PostConstruct
    public void init() {
        if (hikariDataSource != null) {
            log.debug("Monitoring the datasource");
            // remove the factory created by HikariDataSourceMetricsPostProcessor until JHipster migrate to Micrometer
            hikariDataSource.setMetricsTrackerFactory(null);
            hikariDataSource.setMetricRegistry(metricRegistry);
        }
    }
}
```
 
## Configure application external classpath
Add next step to the `src/main/docker/Dockerfile`
```
RUN apt-get update \
        && apt-get install -y --no-install-recommends --no-install-suggests zip unzip \
        && rm -rf /var/lib/apt/lists/*
```

Modiffy `src/main/docker/entrypoint.sh`:
```
if [ -n "${APPLICATION_EXTERNAL_CLASSPATH}" ]; then
    echo "
    Found external application classpath ${APPLICATION_EXTERNAL_CLASSPATH}
    app.war will be modified
    Next libs found in external classpath:
    $(ls ${APPLICATION_EXTERNAL_CLASSPATH})
    "
    mkdir /tmp/app
    unzip -qq app.war -d /tmp/app
    cp -vR ${APPLICATION_EXTERNAL_CLASSPATH}/* /tmp/app/WEB-INF/lib
    cd /tmp/app
    zip -r -0 -q - . > /app.war
    rm -rf /tmp/app
    cd /
fi
```
Setup path to the folder with external libs by specifying environment variable **APPLICATION_EXTERNAL_CLASSPATH**

## Test adaptation
Add XM specific mocks and configurations in application tests to make it working:

**WebappTenantOverrideConfiguration**
```java
package <base.package.config>;

import com.icthh.xm.commons.config.client.repository.TenantConfigRepository;
import org.mockito.Mockito;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class WebappTenantOverrideConfiguration {

    @Bean
    @Qualifier("webappTenantConfigRepository")
    public TenantConfigRepository webappTenantConfigRepository() {
        TenantConfigRepository repository = Mockito.mock(TenantConfigRepository.class);
        Mockito.doNothing().when(repository).updateConfig(Mockito.anyString(),
            Mockito.anyString(),
            Mockito.anyString());
        return repository;
    }
}
```

**TenantConfigMockConfiguration**
```java
package <base.package.config>;

import com.icthh.xm.commons.config.client.repository.TenantConfigRepository;
import com.icthh.xm.commons.config.client.repository.TenantListRepository;
import com.icthh.xm.commons.config.client.service.TenantConfigService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.Collections;
import java.util.Set;

import static org.mockito.Matchers.any;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

@Configuration
public class TenantConfigMockConfiguration {

    private Set<String> tenants = Collections.singleton("XM");

    @Bean
    public TenantListRepository tenantListRepository() {
        TenantListRepository mockTenantListRepository = mock(TenantListRepository.class);

        doAnswer(mvc -> tenants.add(mvc.getArguments()[0].toString()))
            .when(mockTenantListRepository).addTenant(any());

        doAnswer(mvc -> tenants.remove(mvc.getArguments()[0].toString()))
            .when(mockTenantListRepository).deleteTenant(any());

        when(mockTenantListRepository.getTenants()).thenReturn(tenants);
        return mockTenantListRepository;
    }

    @Bean
    public TenantConfigRepository tenantConfigRepository() {
        TenantConfigRepository tenantConfigRepository = mock(TenantConfigRepository.class);
        return tenantConfigRepository;
    }

    @Bean
    public TenantConfigService tenantConfigService() {
        return mock(TenantConfigService.class);
    }
}
```

**Modiffy application.yml**
```
xm-config:
    enabled: false

application:
    kafka-system-topic: system_topic
    kafka-system-queue: system_queue
    tenant-ignored-path-list: /swagger-resources/configuration/ui, /management/health, /oauth/token_key, /h2-console
    lep:
        tenant-script-storage: XM_MS_CONFIG
        lep-resource-path-pattern: /config/tenants/{tenantName}/entity/lep/resources/**/*
```

## Troubleshooting
### Issue with Kotlin DSL to use OpenAPI generator

There is an issue with Kotlin DSL to use OpenAPI generator in Gradle version 4.10.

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
