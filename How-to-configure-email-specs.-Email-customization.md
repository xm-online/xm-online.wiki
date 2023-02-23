Check that tmf-ms-communication has version version=2.0.29 or higher in gradle.properties

# General information
Templates should have name as language key. 
For example: `en.ftl`

You are able to create multilanguage email templates.

Freemarker templates should be located by the following path:
1. Custom email templates: `config/tenants/{tenantName}/communication/custom-emails/**/{langKey}.ftl`
2. Email specification templates: `config/tenants/{tenantName}/communication/emails/**/{langKey}.ftl`

_**Notes:**_ custom email templates take precedence over email templates and will be used first.

# Configuration
## How to configure email specification
Email specification should be located by the following path: `config/tenants/{tenantName}/communication/email-spec.yml`.
### General email specification structure
The general structure has following fields:

* `langs`  - array of languages.
*  `emails` :
* *  `templateKey` - template unique identifier
  *  `name` - template specification name
  *  `subjectTemplate` - localized subject for this template specification
  *  `emailFrom` - localized sender field
  *  `templatePath` - relative path to the freemarker template under `emails` folder
  *  `dependsOnTemplateKeys` - array of template keys on which this template depends
  *  `contextExample` - template details context value that should be valid by contextSpec
  *  `contextSpec` - json schema of template context
  *  `contextForm` - json form that will display template details context 
### Example of email specification
 ```
---
langs:
    - en
    - uk
emails:
    - templateKey: baseKey
      name: "Base template"
      subjectTemplate: { en: "Default base subject", uk: "Базова тема за замовчуванням" }
      emailFrom: { en: "Default email", uk: "Поле від за замовчуванням" }
      templatePath: activation/base
      dependsOnTemplateKeys: []
      contextExample: |
            {
                "baseName": "Default base name"
            }
      contextSpec: |
            {
                "type": "object",
                "properties": {
                    "baseName": { "type": "string" }
                }
            }
      contextForm: |
            {
              "form": [
                 { "key": "baseName", "title": { "en": "Base name" }, "type": "string" }
              ]
            }
```

## How to configure custom email specification
Custom emails allow to override default subject and emailFrom email specification fields.

Custom email specification should be located by the following path: `config/tenants/{tenantName}/communication/custom-email-spec.yml`.
### General email specification structure
The general structure has following fields:
*  `emails` 
* *  `templateKey` - existing email specification templateKey
  *  `subjectTemplate` - localized subject for this template specification that will override existing email specification subject
  *  `emailFrom` - localized sender field that will override existing email specification emailFrom field



### Example of custom email specification
```
---
emails:
    - templateKey: baseKey
      subjectTemplate: {en: "Custom base subject", uk: "Змінена базова тема"}
      emailFrom: {en: "Custom base email", uk: "Змінене базове поле"}

```
## How to import email specifications in template
You can use in templates your email template specifications that you described before. To import template you described in specification you must add import tag in the freemarker template:
`<#import "<TEMPLATE_KEY>" as <VARIABLE>>`

Example of import email template specification by key:
```
<#import "/baseKey" as bodyContent>
<@bodyContent.body>
    <p>This is main content</p>
</@bodyContent.body>
```
_**Notes:**_ you must use `/` before template key in imports for the correct import.

## How to send emails via kafka
### Configuration
To receive and send messages via kafka you should enable feature inside tmf-ms-communication microservice in `application.yml`: 

`application.topicSpec.enabled = true`

Alternatively, it can be overridden using environment variables.

This allows you to listen to a `topic-spec.yml` file that contains kafka properties and create kafka consumers.
#### Topic spec structure
The topic specification has the following structure:
* `kafkaQueueParams`:
* * `retriesCount` - number of attempts to retry kafka
  * `backOffPeriod` - allowed back off period
  * `deadLetterQueue` - the name of the queue where failed messages will be placed
  * `isolationLevel` - isolation level
  * `maxPollInterval` - max poll interval
#### Topic specification example
```
---
kafkaQueueParams:
  retriesCount: 3
  backOffPeriod: 10000
  deadLetterQueue: kafka-test-queue-dead-queue
  isolationLevel: read_uncommitted
```
### Sending email messages to kafka
The queue name must have: `%s` instead of the tenant name, which will be replaced by the tenant name during processing.

For example: `application.communication.kafka-communication-queue = communication_%s_queue`

If you need to send email messages in the microservice in kafka, please follow these steps:
1. Update `xm-commons` version up to 2.2.26
2. Create or override using environment variables application property: `application.communication.kafka-communication-queue`
3. Create and fill in `CommunicationMessage` with your email details
4. Use `CommunicationService` from xm-commons to send messages to the kafka

_**Note:**_ if you don't have application property `application.communication.kafka-communication-queue` the messages will be sent to the default queue: `communication_<TENANT_NAME>_queue`

#### Example of sending email message to the kafka
In this example we will use default kafka queue.

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.icthh.xm.commons.messaging.communication.CommunicationMessage;
import com.icthh.xm.commons.messaging.communication.CommunicationMessageBuilder;
import com.icthh.xm.commons.messaging.communication.service.CommunicationService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.HashMap;

@Component
@RequiredArgsConstructor
public class CommunicationSenderExample {

    private final CommunicationService communicationService;
    private final ObjectMapper objectMapper;

    public void sendCommunicationEvent() {
        CommunicationMessage communicationMessage = new CommunicationMessage();
        communicationMessage.setCharacteristic(new ArrayList<>());
        communicationMessage.setSubject("subject");
        communicationMessage.setType("Email");
        communicationMessage = new CommunicationMessageBuilder(communicationMessage, objectMapper)
            .addSenderId("sender@email.com")
            .addReceiverEmail("receiver@email.com")
            .addLanguage("en")
            .addTemplateName("templateName")
            .addTemplateModel(new HashMap<>())
            .build();

        communicationService.sendEmailEvent(communicationMessage);
    }
}

```

#### Sending email message to kafka using xm-uaa
Check that xm-uaa has version version=2.2.32 or higher in gradle.properties

Currently xm-uaa allows you to send emails over a communication by first sending them to kafka.

To enable this feature you have to change in application properties or override it using environment variables: `application.communication.enabled = true`

After this change, all emails will be sent from communication but you still have to set `application.communication.kafka-communication-queue` property if you have your custom queue.

### Receiving email messages from kafka
To receive messages from kafka you have to override using environment variable property if you don't use default communication kafka queue: `email-queue-name-template`. For example: `email-queue-name-template = custom_%s_kafka_queue`

Otherwise, you will be able to receive messages from default kafka queue: `communication_<TENANT_NAME>_queue`.

## Get template details
API that provides the ability to get template details by templateKey and langKey.
### URL structure:
`https://host/communication/api/templates/<TEMPLATE_KEY>/<LANG_KEY>`
### Response structure
The response has following structure:
* `subjectTemplate` - subject of existing template. Can be overridden by custom-email-specification.
* `emailFrom` - sender of existing template. Can be overridden by custom-email-specification.
* `content` - content of existing template.
* `langs` - array of lang keys which support current template.
* `templatePath` - the path where the current template is located. Consists of: `<tenant>/<relativePath>/<langKey>`
### Curl example
```
curl --location --request GET 'https://host/communication/api/templates/base/en' `
 --header <TOKEN>
```
### Response example
```
{
    "subjectTemplate": "Custom base subject ",
    "emailFrom": "Custom base email",
    "content": "\n<#macro body>\n    <!doctype html>\n    <html>\n    <body>\n    <p>This is body content start</p>\n    <#nested>\n    <p>This is body content end</p>\n    </body>\n    </html>\n</#macro>",
    "langs": [
        "en",
        "uk"
    ],
    "templatePath": "XM/base/en"
}
```

## Render template
API that provides the ability to render any templates with email specification imports.
### URL structure
`https://host/communication/api/templates/render`
### Request structure
The request has following structure:
* `content` - freemarker content to render.
* `model` - template variables object.
* `langKey` - language key.
* `templatePath` - template path to resolve imports from email specification.
### Response structure
The response has following structure:
* `content` - rendered content. 
### Curl example
```
curl --location --request POST 'https://host/communication/api/templates/render'
--header <TOKEN>
--header 'Content-Type: application/json' \
--data-raw '{
"content": "<#import '\''/baseKey'\'' as bodyContent><@bodyContent.body>  <p> Dear ${user.firstName} ${user.lastName}</p>  <p>This is base main content </p>  </@bodyContent.body> ",
    "model": {
        "user": {
            "firstName": "Name",
            "lastName": "Surname"
        }
        
    },
    "lang": "en",
    "templatePath": "XM/base/en"
```
### Response example

```
{
    "content": "<html>\n    <body>\n    <p>This is body content start</p>\n  <p> Dear Name Surname</p>  <p>This is base main content </p>  <p>This is body content end</p>\n    </body>\n    </html>\n "
}
```