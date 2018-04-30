# How to configure a user interface

## Search configuration

`search` element in UI configuration file contains list of `patterns`. Each pattern contains:
* `regexp` - reguar expresention to detect pattern.
* `query` - search query prefix based on [Query Syntax](how-to-use-query-string-syntax) that will be concatenated with search field.
* `routerLink` - list with static segments of the final URL that will be used in navigation for each item in search result.
* `fields` - tag contains array with displayed fields
  * `field` - name of general entity or `dataSpec` parameters. For example: `name`, `description`, `data.vin`, etc.
  * `title` - column localized name via map structure

Example:
```yaml
search:
    patterns:
      - regexp: '[a-zA-Z][a-zA-Z]\d\d\d\d[a-zA-Z][a-zA-Z]'
        query: 'typeKey:"RESOURCE.CAR" AND data.registrationNumber:'
        routerLink: 
          - /dashboard
          - main
        fields:
          - field: name
            title: Name
          - field: typeKey
            title: { "en": "Type" }
          - field: description
            title: Description
```

The file starts with the `---` and then contains `types` element:
```yaml
---
types:
    - ...
    - ...
```