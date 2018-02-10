# How to specify forms

## Field types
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