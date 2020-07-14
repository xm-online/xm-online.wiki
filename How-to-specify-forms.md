# How to specify forms

## Field types

### External Select

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-field-ext-select.png" width="400">

* type - `ext-select`
* `url` - ULR for the REST GET request, where result should be JSON array
* `labelField` - selector for the name
* `valueField` - selector for the value
* `placeholder` - localized placeholder name via map structure
* `link` - config object for deep link to current selected entity in applications (works only if **url** specified)
* `link.iconName` - icon name from material icons
* `link.iconColor` - icon color (for example #9E3B25)
* `link.privileges` - privileges to check where there icon should be displayed or not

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
      "link": {
          "iconName": "remove_red_eye",
          "iconColor": "#9E3B25",
          "privileges": ["CAN.SEE_APP"]
      },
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

### Query Select

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-field-ext-select.png" width="400">

* `type` - `ext-query-select`
* `key` - data ID
* `title` - element title
* `minQueryLength` - min amount of symbols to be entered, to start search 
* `url` - ULR for the REST GET request, where result should be placed
* `labelField` - label
* `valueField` - value
* `arrayField` - options array
* `placeholder` - localized placeholder name via map structure

Form playground example:
```json
{
  "schema": {
      "type": "object",
      "properties": {
          "wasteItemId": { "type": "number" }
      },
      "required": ["wasteItemId"]
}
,
  "layout": {
    "form": [
      {"key" : "wasteItemId", 
       "title" : "Select type", 
       "minQueryLength": 2, 
       "type": "ext-query-select", 
       "url" : "/entity/api/functions/SEARCH-WASTE-ITEMS", 
       "labelField" : "name", 
       "valueField" : "id", 
       "arrayField": "data.items", 
       "placeholder" : "Select type"}
    ],
  "data": {}
}
```

Result data example:
```json
{
  "extSelect": "a255cc76-e0b8-a8ec-c9b8-f8ecb9687bd9"
}
```

### Extended Textarea

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-field-ext-textarea.png" width="400">

* type - `ext-texarea`
* `height` - sets the height of the textarea. The height does not include padding, borders, or margins; it sets the height of the area inside the padding, border, and margin of the textarea.

Form playground example:
```json
{  
  "schema":{  
    "type":"object",
    "properties":{  
      "extTextarea":{  
        "type":"string"
      }
    }
  },
  "form":[  
    {  
      "key":"extTextarea",
      "title":"",
      "type":"ext-textarea",
      "height": "150px"
    }
  ]
}
```

Result data example:
```json
{
  "extTextarea": "Why do we use it?\nIt is a long established fact that a reader will be distracted by the readable content of a page when looking at its layout. The point of using Lorem Ipsum is that it has a more-or-less normal distribution of letters, as opposed to using 'Content here, content here', making it look like readable English."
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

### Multilingual input

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-field-multilingual-input.png" width="400">

* type - `multilingual-input`
List of languages based on the UI configuration or all available languages if not configured for the tenant.

Form playground example:
```json
{
   "schema":{
      "type":"object",
      "properties":{
         "name":{
            "type":"array",
            "items":{
               "type":"object",
               "properties":{
                  "languageKey":{
                     "type":"string"
                  },
                  "name":{
                     "type":"string"
                  }
               }
            }
         }
      }
   },
   "form":[
      {
         "key":"name",
         "title":"",
         "type":"multilingual-input"
      }
   ],
   "data":{
      "name":[
         {
            "languageKey":"en",
            "name":"English"
         }
      ]
   }
}
```

Result data example:
```json
{
  "name": [
    {
      "languageKey": "en",
      "name": "English"
    }
  ]
}
```