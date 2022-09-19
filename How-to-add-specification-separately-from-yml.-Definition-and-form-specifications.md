Check that xm-ms-entity has version version=2.2.29 or higher in gradle.properties
# General information
Separation from the general spec allows the user to build jsonSpec and jsonForm in parts using definitions and forms.

The user has the option of loading data from external json file and writing inline in the definition/form blocks.

The general structure of definitions and forms has 3 fields:
* `key` - Unique key-name
* `ref` - reference to external json file from entity folder.
* `value` - inline value

**Notes**: external files must be located by the following path:

For the definitions:
`config/tenants/{tenantName}/entity/xmentityspec/definitions/{filename}`

For the forms:
`config/tenants/{tenantName}/entity/xmentityspec/forms/{filename}`

# How it works?
Definitions:
When injecting a definition we must use `$ref` and have the `xmEntityDefinition` keyword. Thanks to the keyword, the `xmEntityDefinition` field will be added to the end of jsonSpec and thanks to the json format and $ref support we will refer to the object we created at the end of the spec.

Forms:
When embedding a form we must use `$ref` and have the `xmEntityForm` keyword. With forms a different approach is taken, instead of the `$ref: #/xmEntityForm` object, a value will be supplied that will be taken from value or from an external json file. If an array is defined in a file, it will be extracted and separate json objects will be created.

# Configuration
## How to create definition
1. Add definition block to the: `xmentityspec.yml`
```
types: 
...
definitions:
```

2. Fill out the definition block.
   User has several approaches to initialize definitions:
* Create only reference to external json file.
```
definitions:
 - key: key
   ref: xmentityspec/definitions/file.json
```
* Create only inline value:
```
definitions:
 - key: key
   value: |
     {
        "type": "number"
     }
```
* Use both options.

**Notes**: If the value exists then it takes precedence over the reference and will be used instead of the reference.
```
definitions:
 - key: key
   ref: xmentityspec/definitions/file.json
   value: |
     {
        "type": "number"
     }
```

3. Create reference inside spec to the definitions.

If you want to add definition you should add `"$ref"` and have `xmEntityDefinition` keyword.

_Example_: `"$ref": #/xmEntityDefinition/{key}`

User can add reference to the nested class as well.
In case of a reference to a nested class, the full json content will still be added.

_Example_: `"$ref": #/xmEntityDefinition/{key}/{className}`

## How to create form

1. Add forms block to the: `xmentityspec.yml`
```
types: 
...
forms:
```

2. Fill out the form block.
   User has several approaches to initialize forms:
* Create only reference to external json file.
```
forms:
 - key: key
   ref: xmentityspec/forms/file.json
```
* Create only inline value:
```
forms:
 - key: key
   value: |
     {
        "key": "value"
     }
```
* Use both options.

**Notes**: If the value exists then it takes precedence over the reference and will be used instead of the reference.
```
forms:
 - key: key
   ref: xmentityspec/forms/file.json
   value: |
     {
        "key": "value"
     }
```
3. Create reference inside form to the forms.

If you want to add form you should add `"$ref"` and have `xmEntityForm` keyword.

_Example_: `{ "$ref": #/xmEntityForm/{key} }`

If you want to add form for sub object, you need to specify object field name in key field.

_Example_: `{ "$ref": #/xmEntityForm/{key}, "key": "objectField" }`

## Full example
**Input:**
```
types:
  - key: Product
    dataSpec: |
      {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "price": {
            "$ref": "#/xmEntityDefinition/price"
          },
          "personalData": {
            "$ref": "#/xmEntityDefinition/personalData"
          }
        }
      }
    dataForm: |
      {
        "form": [
          {
            "key": "name",
            "type": "string"
          },
          {
            "key": "price",
            "$ref": "#/xmEntityForm/price"
          },
          {
            "key": "personalData",
            "$ref": "#/xmEntityForm/personalData"
          }
        ]
      }

  - key: User
    dataSpec: |
      {
        "type": "object",
        "properties": {
          "login": {
            "type": "string"
          }
        },
        "$ref": "#/xmEntityDefinition/personalData"
      }
    dataForm: |
      {
        "form": [
          {
            "key": "login",
            "type": "string"
          },
          {
            "$ref": "#/xmEntityForm/personalData"
          }
        ]
      }

definitions:
  - key: price
    value: |
      {
        "type": "object",
        "properties": {
          "amount": {
            "type": "number"
          },
          "unit": {
            "type": "string",
            "enum": [
              "USD",
              "EUR"
            ]
          }
        }
      }
  - key: address
    value: |
      {
        "type": "object",
        "properties": {
          "city": {
            "type": "string"
          },
          "street": {
            "type": "string"
          },
          "buildingNumber": {
            "type": "number"
          }
        }
      }
  - key: personalData
    value: |
      {
        "type": "object",
        "properties": {
          "firstName": {
            "type": "string"
          },
          "lastName": {
            "type": "string"
          }
        },
        "$ref": "#/xmEntityDefinition/address"
      }

forms:
  - key: price
    value: |
      [
        {
          "key": "price.amount",
          "type": "number"
        },
        {
          "key": "price.unitKey"
        }
      ]
  - key: address
    value: |
      [
        {
          "key": "city",
          "type": "string"
        },
        {
          "key": "street",
          "type": "string"
        },
        {
          "key": "buildingNumber",
          "type": "string"
        }
      ]
  - key: personalData
    value: |
      [
        {
          "key": "firstName",
          "type": "string"
        },
        {
          "key": "lastName",
          "type": "string"
        },
        {
          "$ref": "#/xmEntityForm/address"
        }
      ]
```

**Output:**
As a result, the user can send the following entities and they will be processed successfully:

Product entity:
```
{
  "name": "username",
  "price": {
    "amount": 123,
    "unit": "USD"
  },
  "personalData": {
    "fistName": "User",
    "lastName": "Login",
    "city": "string",
    "street": "string",
    "buildingNumber": 123
  }
}
```
User entity:
```
{
 "login": "userLogin",
 "fistName": "User",
 "lastName": "Login",
 "city": "string",
 "street": "string",
 "buildingNumber": 123
}
```
