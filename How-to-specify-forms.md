# How to specify forms

## Field types
### External Select

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-field-ext-select.png" width="400">

* type - `ext-select`
* `url` - ULR for the REST GET request, where result should be JSON array
* `labelField` - selector for the name
* `valueField` - selector for the value
* `placeholder` - localized placeholder name via map structure

Form playground example:
```json
{  
  "schema":{  
    "type":"object",
    "properties":{  
      "extSelect":{  
        "type":"string"
      }
    }
  },
  "form":[  
    {  
      "key":"extSelect",
      "title":"",
      "type": "ext-select",
      "url": "/entity/api/xm-entities?typeKey=LOT.CAR&page=0&size=100&sort=id,asc",
      "labelField": "name",
      "valueField": "key",
       "placeholder": { "en": "Select car" }
    }
  ]
}
```

Result data example:
```json
{
  "extSelect": "a255cc76-e0b8-a8ec-c9b8-f8ecb9687bd9"
}
```

### Current Location

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-field-current-location.png" width="400">

* type - `current-location`
* `isShowCoordinates` - will hide or show location information: latitude and longitude
* `isShowMap` - will hide or show map with marker

Form playground example:
```json
{  
  "schema": {  
    "type": "object",
    "properties": {  
      "currentLocation": {  
        "type": "string"
      }
    }
  },
  "form":[  
    {  
      "key": "currentLocation",
      "title": "",
      "type": "current-location",
      "isShowCoordinates": true,
      "isShowMap": true
    }
  ]
}
```

Result data example:
```json
{
  "currentLocation": "50.3728383,30.4265232"
}
```