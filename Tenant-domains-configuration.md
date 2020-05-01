# Tenant domains configuration

Tenant domains could be configured into `tenant-domains.yml` that locates into the `config/tenants` folder.
File format example:
```
---
# Put your custom domains here:
#<tenantKey>:
#    - "<domain1>"
#    - "<domain2>"

#Example
xm:
    - "test.com"
    - "bla.bla.com"
    - "localhost"
```