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