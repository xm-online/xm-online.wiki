# Entity fields with unique values

## Configuration
To make entity field value with unique constraint there is enough to mark field in JSON schema with element `"unique": true`. A final `dataSpec` element in entity specification could be:
```json
{
  "type": "object",
  "properties": {
    "email": { "type": "string", "unique": true},
    "сustomerId": { "type": "string" }
  }
}
```

## Logic
This logic works based on the RDBMS constraint on the table `UNIQUE_FIELD` with fields:
* `field_json_path` - JSON path to the filed in `dataSpec`.
* `field_value` - field value, that should be unique.
* `entity_type_key` - entity type key, so unique fileds will be scope of one concrete type.
* `xm_entity_id` - reference to the entity.

Unique constraint on fields `field_json_path`, `field_value` and `entity_type_key`.
