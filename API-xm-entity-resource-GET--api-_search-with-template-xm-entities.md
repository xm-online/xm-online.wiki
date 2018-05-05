# xm-entity-resource GET /api/_search-with-template/xm-entities

## Objective

This API could be used to search XM entities with the hidden elastic search query in the HTTP request.

## Parameters
* `template` - a template identifier from the [search-templates.yml](https://github.com/xm-online/xm-online/wiki/Configuration-file---search-templates.yml).
* `templateParams` - a named parameters for the template.

## Examples of permission configuration:
```yaml
- privilegeKey: "XMENTITY.SEARCH.TEMPLATE"
  resourceCondition: "#template == CAR_BY_NAME
```

## curl example
```
curl -X GET --header 'Accept: application/json' --header 'Authorization: Bearer <token>' 'https://host/entity/api/_search-with-template/xm-entities?template=BY_STATE&templateParams%5Bstate%5D=NEW'
```