# Configuration file - tenant-config.yml

## XM Entity concurrent modifications detection

The XM^online could use a version field to detect concurrent modifications to the same XM Entity. When the MS Entity runtime detects an attempt to concurrently modify the same XM Entity, it throws an exception to the transaction attempting to commit last. This option disabled by default, but you could enable it:
```yaml
---
entityVersionControl:
    enabled: true
```