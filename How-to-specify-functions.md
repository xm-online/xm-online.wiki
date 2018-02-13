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
