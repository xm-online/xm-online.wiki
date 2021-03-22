# How to specify functions

## Functions types
### Area function

Area function based on the Leaflet and provides a possibility to add OpenStreetMap data.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-function-area-search-region.png" width="800">

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-function-area.png" width="800">

* type - `AREA`

Configuration example:
```yaml
      functions:
          - key: AREA
            name: { en: "Area" }
            contextDataSpec: |
                             {
                                "type":"object",
                                "properties":{
                                   "polygons":{
                                      "items":{
                                         "properties":{
                                            "fillColor":{
                                               "title":"The fill color",
                                               "type":"string"
                                            },
                                            "fillOpacity":{
                                               "title":"The fill opacity",
                                               "type":"number"
                                            },
                                            "paths":{
                                               "items":{
                                                  "properties":{
                                                     "lat":{
                                                        "title":"The lat",
                                                        "type":"number"
                                                     },
                                                     "lng":{
                                                        "title":"The lng",
                                                        "type":"number"
                                                     }
                                                  },
                                                  "type":"object"
                                               },
                                               "type":"array"
                                            },
                                            "strokeColor":{
                                               "title":"The stroke color",
                                               "type":"string"
                                            },
                                            "strokeOpacity":{
                                               "title":"The stroke opacity",
                                               "type":"number"
                                            },
                                            "strokeWeight":{
                                               "title":"The stroke weight",
                                               "type":"integer"
                                            }
                                         },
                                         "type":"object"
                                      },
                                      "type":"array"
                                   }
                                }
                             }
```
### Return file (bytes[]) by function
Function key should start from **EXPORT-ARRAYBUFFER-**
Configuration example:
```yaml
      functions:
      - key: EXPORT-ARRAYBUFFER-BALANCES
        name: { en: "Export balances" , uk: "Експортувати баланси"}
        actionName: { en: "Export balances" , uk: "Експортувати баланси"}
        withEntityId: false
        saveFunctionContext: false
        onlyData: true
        inputSpec: |
          {
            "type": "object",
            "properties": {
                 "startDate": {
                      "title": "Встановіть дату початку",
                      "type": "string"
                 },
                 "endDate": {
                      "title": "Встановіть дату кінця",
                      "type": "string"
                 }
            },
            "required": ["startDate"]
          }
        inputForm: |
                             {
                                  "form":
                                         [
                                             { "key": "startDate",
                                               "title": "Встановіть дату початку",
                                               "type": "date"
                                             },
                                             { "key": "endDate",
                                               "title": "Встановіть дату кінця",
                                               "type": "date"
                                             }
                                         ],
                                         "options": {
                                                 "defautWidgetOptions": {
                                                       "validationMessages": {
                                                       "required": {"en": "This field is required!"}
                                                       }
                                                 }
                                           }
                             }
```

## Function input validation
You can validate function input by json schema.
To apply this validation you should specify inputSpec of function and enable validateFunctionInput.
Example^
```
      functions:
        - key: MY-FUNCTION
          name: {en: "my function"}
          actionName: {en: "my function"}
          validateFunctionInput: true
          inputSpec: |
            {
              "type" : "object",
              "additionalProperties" : false,
              "properties" : {
                "firstPropetry" : {"type":  "number"},
                "secondPropetry" : {"type":  "number"}
              }
            }
```