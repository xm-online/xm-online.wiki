## Introduction

From version 3.0.4 available api that allow to store save ui operation data in database.

## Data model

UiData:
```
    Long id;
    String key;
    String owner; // set automatically from token user_key or client_id if user_key is not present
    String typeKey; // type of data, have to be specified in configuration
    Map<String, Object> data = new HashMap<>();
    Instant createdDate = Instant.now(); // set automatically
    Instant updateDate = Instant.now(); // set automatically
    Integer version; // for optmistic lock
```

## How to configure

Put yml file with spec to folder config/tenants/<TENANT>/dashboard/ui-data-spec/

Example:
config/tenants/<TENANT>/dashboard/ui-data-spec/you-spec-file.yml

#### Yaml specification have next structure:

UiDataSpec:
```yaml
items:
 - key: # type 
   dataSpec: # string. json schema for data field
   dataFrom: # optional
   disableJsonSchemaValidation: false # if true, validation data field by json schema will be skipped
definitions:
 - key:
   value:
forms:
 - key:
   value:
```

#### Specification example:
```yaml
items:
  - key: MODEL_BUILDER_VERSION
    # language=json
    dataSpec: |
      {
        "$schema": "http://json-schema.org/draft-04/schema",
        "type": "object",
        "properties": {
          "comment": {
            "type": "string"
          },
          "uiState": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {                
                "path": {"type": "string"},
                "content": {"type": "string"}
              }
            }
          },
          "beSpec": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "path": {"type": "string"},
                "content": {"type": "string"}
              }
            }
          }
        }
      }
```

## Api
### Available next api:

- 1 - CRUD operations with data
- 1.1 - POST PUT
`/dashboard/api/ui/data`
- 1.2 - GET with filtration
`/dashboard/api/ui/data?typeKey=optional&key=optional&owner=optional&page=0&size=10&sort=createdDate,desc` 

- 1.3 - GET current user data with filtration
`/dashboard/api/ui/data/own?typeKey=optional&key=optional&page=0&size=10&sort=createdDate,desc`

- 1.4 - GET by id
`/dashboard/api/ui/data/{id}`

- 1.5 - DELETE by id
`/dashboard/api/ui/data/{id}`

- 1.6 - GET list by key
`/dashboard/api/ui/data/{typeKey}/{key}?page=0&size=10&sort=createdDate,desc`

## Use cases

### Specification versions

We have entity mode builder, function model builder etc.
And we need save version of model in database.
- Define in specification item with typeKey MODEL_BUILDER_VERSION (see full in specification example)
- Post version with next structure:
```
key: entity or function (depends on widget)
typeKey: MODEL_BUILDER_VERSION
data: {some business data}
```
- Get last 100 versions by key and typeKey
  dashboard/api/ui/data/MODEL_BUILDER_VERSION/${key}?page=0&size=100&sort=createdDate,desc

### User wizard state

We have wizard with 3 steps. And we need save state of wizard for user.
- Define in specification item with typeKey WIZARD_STATE

- When user open wizard, get last state for USER by key and typeKey
dashboard/api/ui/data/own?typeKey=WIZARD_STATE&key=wizard_identifier?page=0&size=1&sort=createdDate,desc

- If state not exists, then post state with next structure:
```
key: wizard_identifier
typeKey: WIZARD_STATE
data: {some business data}
```
- If state exists, then update state using PUT
```
id: id_from_response
key: wizard_identifier
typeKey: WIZARD_STATE
data: {some business data}
```

