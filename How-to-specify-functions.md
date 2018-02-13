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
            name: { en: "Area", ru: "Area" }
            contextDataSpec: |
                             {
                                "type":"object",
                                "properties":{
                                   "polygons":{
                                      "items":{
                                         "properties":{
                                            "fillColor":{
                                               "title":"The fillcolor schema",
                                               "type":"string"
                                            },
                                            "fillOpacity":{
                                               "title":"The fillopacity schema",
                                               "type":"number"
                                            },
                                            "paths":{
                                               "items":{
                                                  "properties":{
                                                     "lat":{
                                                        "title":"The lat schema",
                                                        "type":"number"
                                                     },
                                                     "lng":{
                                                        "title":"The lng schema",
                                                        "type":"number"
                                                     }
                                                  },
                                                  "type":"object"
                                               },
                                               "type":"array"
                                            },
                                            "strokeColor":{
                                               "title":"The strokecolor schema",
                                               "type":"string"
                                            },
                                            "strokeOpacity":{
                                               "title":"The strokeopacity schema",
                                               "type":"number"
                                            },
                                            "strokeWeight":{
                                               "title":"The strokeweight schema",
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
