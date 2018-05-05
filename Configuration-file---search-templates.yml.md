# Configuration file - search-templates.yml

File format:
```yaml
---
<TEMPLATE-KEY>:
    query: <SEARCH QUERY>
```

Where:
* **TEMPLATE-KEY** - unique template identifier.
* **SEARCH QUERY** - search query based on [Query Syntax](how-to-use-query-string-syntax) with parameters placeholders.

Example:
```yaml
---
BY_NAME:
    query: name:${name}
BY_TYPEKEY:
    query: typeKey:${typeKey}
```