# How to manage dashboards
## Dashboards
### Dashboard storage configuration
To enable storage configuration you need to override environment for property application.storage.store-configuration-enabled:
```
APPLICATION_STORAGE_STORE_CONFIGURATION_ENABLED=true
```
and create configuration file (**IN ALL TENANTS**) for xm-ms-dashboard according to name pattern:
```
/config/tenants/{tenantName}/dashboard/dashboardspec.yml
```
The dashboard storage configuration file starts with the `---` and then contains configuration elements:

```yaml
---
dashboardStoreType: MSCONFG
```
* `dashboardStoreType` - dashboard storage type. Possible values:
  * `MSCONFG` - store dashboards in the ms-config-repository
  * `RDBMS` - store dashboards in the relational database

You can change the type of dashboards storage by changing it in the configuration file.

### Adding new dashboards
To create a new dashboard:
`POST http://localhost:4200/dashboard/api/dashboards/` with JSON in the body.
```json
{
    "name": "<dashboard name>",
    "owner": "<user key>",
    "isPublic": false
}
```
### Dashboard slugs
URL will look like `/dashboard/<dashboard id>` by default. But, it's possible to define dashboard slug URL in config section.
```json
{
    "name": "<dashboard name>",
    "owner": "<user key>",
    "config": {
        "slug": "<slug name>"
    },
    "isPublic": false
}
```

### Dashboard localized name
Dashboard name could be localized in the menu via configuration
```json
{
    "name": "<dashboard name>",
    "owner": "<user key>",
    "config": {
        "name": {
            "en": "<localized dashboard name>",
        }
    },
    "isPublic": false
}
```

### Dashboard groups
By default, all dashboards will be shown in Dashboard group. But, there is a possibility to configure dashboards in groups.

Example for the separate group:
```json
{
    "name": "<dashboard name>",
    "owner": "<user key>",
    "config": {
        "menu":{  
            "group":{  
                "key": "<GROUP-KEY>",
                "name":{  
                    "en": "<group name>"
                }
            }
        }
    },
    "isPublic": false
}
```

Example without group:
```json
{
    "name": "<dashboard name>",
    "owner": "<user key>",
    "config": {
        "menu":{  
            "group": { }
        }
    },
    "isPublic": false
}
```
### Icons in Dashboard menu
By default, all dashboards are combined in Dashboard group and have predefined icon or letter. In addition we have possibility to specify icon in the Dashboard group or assign it for each.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/assets/img/wiki/XM2-dashboard-icons-in-menu.png" width="145">

Dashboard or Dashboard group icon could be set up in the menu via configuration and for this we should apply `icon` parameter. To choose value for `icon` use [Material Design icons set](https://material.io/tools/icons/?style=baseline)

Example for single Dashboard: 

```json
{
  "icon": "bookmark",
  "menu": {
    "name": {
      "en": "Main page",
      "ru": "Главная"
    },
    "group": {}
  },
  "slug": "main"
}
```

Example for Dashboard in group: 

```json
{
  "name": {
    "en": "Second",
    "ru": "Second"
  },
  "icon": "filter_2",
  "menu": {
    "group": {
      "key": "SOME-GROUP",
      "name": {
        "en": "Some group",
        "ru": "Some group"
      },
      "icon": "camera"
    }
  },
  "slug": "second"
}
```

And if you want to configure Dashboard without icon use `"icon": "no-icon"`

### Position in Dashboard menu
In General Dashboards or Dashboard groups are sorted by predefined rules. First of all should be shown single Dashboards and after them Dashboards in the group.
If you want to change this order you should use `orderIndex` parameter. This parameter also sets up in the menu via configuration.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-dashboard-prioritization.png" width="145">

Example for sorting Dashboard in group: 

```json
{
  "name": {
    "en": "Second",
    "ru": "Second"
  },
  "icon": "filter_2",
  "orderIndex": 1,
  "menu": {
    "group": {
      "key": "SOME-GROUP",
      "name": {
        "en": "Some group",
        "ru": "Some group"
      },
      "icon": "camera"
    }
  },
  "slug": "second"
}
```

* `orderIndex` - can be negative or positive. Less parameter pushed Dashboard or Dashboard group into first place.
* `groupIsLink` - can be `true` or `false` and used for placing single Dashboards between groups.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-dashboard-beetween-groups.png" width="145">

Example for placing Dashboard between group:

```json
{
  "icon": "low_priority",
  "orderIndex": 1,
  "menu": {
    "name": {
      "en": "Between groups",
      "ru": "Between groups"
    },
    "group": {
      "orderIndex": -8
    },
    "groupIsLink": true
  },
  "slug": "between"
}
```

### Conditions
By default, all dashboards will be shown in the menu. But, there is a possibility to configure conditions when they should or should not be shown. 

`context.get('xmEntityId')` will return `xmEntityId` that chosen from the entity list.

Example for the separate group:
```json
{
    "name": "<dashboard name>",
    "owner": "<user key>",
    "config": {
        "condition": "return context.get('xmEntityId');"
    },
    "isPublic": false
}
```

### Changing dashboard layout
To change a new dashboard layout:
`PUT http://localhost:4200/dashboard/api/dashboards/` with JSON in the body.
```json
{
  "id":951,
  "name":"Main",
  "owner":"89a08ed4-5e7a-4f00-b6db-73c8ee9a0d5f",
  "layout":{
    "layout": [ <layout> ]
  },
  "isPublic":false
}
```
Layout object example:
```json
{
  "class":"row",
  "content":[ { "widget":1001 } ]
},
{
  "class":"row",
  "content":[ { "class":"col-sm-6", "widget":1002 }, { "class":"col-sm-6", "widget":1003 } ]
}
```

## Widgets
### Adding new widgets
`POST http://localhost:4200/dashboard/api/widgets`
```json
{
  "selector":"<widget key>",
  "name":"<widget name>",
  "config":"<configuration>",
  "isPublic":false,
  "dashboard":{
    "id": <dashboard id>
  }
}
```
### Widgets configuration
#### Widget Welcome

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-welcome.png" width="400">

* selector key - `ext-common/xm-widget-welcome`
* `imageSrc` - specifies the URL of an image
* `title` - title name (`Welcome to the XM^online!` default value)
* `subtitle` - title name (`This is your homepage` default value)

Request example:
```json
{  
  "selector":"ext-common/xm-widget-welcome",
  "name":"Welcome",
  "config":{
    "title":"New title",
    "subtitle":"New sub title"
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Sign-in/Sign-up

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-sign-in-up.png" width="400">

* selector key - `xm-widget-sign-in-up`
* `signUpEnabled` - to hide registration posibilitites from widget (default value is `true`)
* `privacyAndTermsEnabled` - to hide terms conditions and privacy policy agreemnet in registration (default value is `false`)
* `privacyAndTerms` - localized list with links to markdown resources (example: `{ "en": "<link>" }`)

Request example:
```json
{  
  "selector":"xm-widget-sign-in-up",
  "name":"Sign-in/Sign-up",
  "config":{  
    "signUpEnabled":false
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Entity

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-entity.png" width="400">

* selector key - `ext-common-entity/xm-widget-entity`
* `grid` - contains row elements to build a layout
  * `class` - row classes (example: `row`)
  * `content` - contains column elements for build a layout
    * `class` - column classes (example: `col-sm-6 col-sm-offset-3`)
    * `component` - entity component name. It could be:
      * `entity-card`
      * `entity-data-card`
      * `function-list-card`
      * `attachment-list`
      * `location-list-card`
      * `link-list`
      * `comment-list`
      * `calendar-card`
      * `timeline`

Request example:
```json
{
  "selector": "ext-common-entity/xm-widget-entity",
  "name": "Entity details",
  "isPublic": false,
  "config": {
    "grid": [
      {
        "class": "row",
        "content": [
          {
            "class": "col-sm-6 col-sm-offset-3",
            "component": "entity-card"
          }
        ]
      }
    ]
  },
  "dashboard": {
    "id": 951
  }
}
```

#### Widget Stats

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-stats.png" width="800">

* selector key - `xm-widget-stats`
* `stats` - tag contains an array with configuration for each statistic block
  * `name` - name of statistic block
  * `color` - color of statistic block
  * `icon` - icon of statistic block based on Google Material Icons
  * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax). Total count header of query uses.

Request example:
```json
{  
   "selector":"xm-widget-stats",
   "name":"Statistic",
   "config":{  
      "stats":[  
         {  
            "name":"Active accounts",
            "color":"blue",
            "icon":"account_circle",
            "query":"typeKey:ACCOUNT* AND stateKey:ACTIVE"
         },
         {  
            "name":"Cars in move",
            "color":"orange",
            "icon":"directions_car",
            "query":"typeKey:RESOURCE.CAR AND data.isMoving:true"
         },
         {  
            "name":"Cars in service",
            "color":"red",
            "icon":"warning",
            "query":"typeKey:RESOURCE.CAR AND stateKey:'IN-SERVICE'"
         },
         {  
            "name":"Charging stations",
            "color":"green",
            "icon":"ev_station",
            "query":"typeKey:'RESOURCE.CHARGING-POINT'"
         }
      ]
   },
   "isPublic":false,
   "dashboard":{  
      "id":951
   }
}
```

#### Widget General map

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-general-map.png" width="800">

* selector key - `ext-common-entity/xm-widget-general-map`
* `groups` - each groups will be present as button switcher with own visualization on the map
  * `name` - name of group of markers
  * `color` - hexidecimal color for marker pin on the map
  * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax). XM Entities locations of query uses.

Request example:
```json
{  
  "selector":"ext-common-entity/xm-widget-general-map",
  "name":"Available cars",
  "config":{  
    "groups":[  
      {  
        "name":"In use",
        "color":"#4CAF50",
        "query":"stateKey:'IN-USE' AND locations.typeKey:RESOURCE.CAR.CURRENT-LOCATION AND locations.longitude:* AND locations.latitude:*"
      },
      {  
        "name":"Available",
        "color":"#CDDC39",
        "query":"stateKey:AVAILABLE AND locations.typeKey:RESOURCE.CAR.CURRENT-LOCATION AND locations.longitude:* AND locations.latitude:*"
      }
    ]
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```
#### Widget Weather

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-weather.png" width="400">

* selector key - `ext-common/xm-widget-weather`
* `city` - city name geocoding

Request example:
```json
{  
  "selector":"ext-common/xm-widget-weather",
  "name":"Weather",
  "config":{  
    "city":"Kiev, Ukraine"
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Clock

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-clock.png" width="400">

* selector key - `ext-common/xm-widget-clock`

Request example:
```json
{  
  "selector":"ext-common/xm-widget-clock",
  "name":"Local time",
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```
#### Widget News

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-news.png" width="800">

* selector key - `ext-common/xm-widget-news`
* `url` - URL to the RRS content
* `size` - count of news in widget that will be shown

Request example:
```json
{  
  "selector":"ext-common/xm-widget-news",
  "name": "Banknote News",
  "config": {
    "size": 3,
    "url": "http://www.banknotenews.com/files/banknotenews.xml"
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```
#### Widget Markdown

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-markdawn.png" width="800">

* selector key - `xm-widget-md`
* `content` - markdown content
* `isEditable` - to provide possibility edit `content`

Request example:
```json
{  
  "selector":"xm-widget-md",
  "name":"Some rich text",
  "config":{  
    "content":"# Header",
    "isEditable":true
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Active calls

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-active-calls-ringing.png" width="800">
<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-active-calls-up.png" width="800">

The widget uses Asterisk ARI interface and gets channels via credentials `asterisk/asterisk`.
More about ARI API: [List all active channels in Asterisk.](https://wiki.asterisk.org/wiki/display/AST/Asterisk+13+Channels+REST+API#Asterisk13ChannelsRESTAPI-list)

* selector key - `xm-widget-active-calls`

Request example:
```json
{  
  "selector":"xm-widget-active-calls",
  "name":"Active calls",
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Tasks

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-tasks.png" width="800">

* selector key - `ext-common-entity/xm-widget-tasks`
* `rootTypeKey` - root type key for tasks visualization. XM Entity specification example:

```yaml
    - key: TASK
      name: { en: "Task", ru: "Задача" }
      isApp: true
      isAbstract: true
      icon: assignment_turned_in
      states:
          - key: TODO
            name: { en: "TODO", ru: "TODO" }
            icon: play_arrow
            color: '#4CAF50'
            next:
                - stateKey: DONE
                  name: { en: "DONE", ru: "DONE" }
                - stateKey: REJECTED
                  name: { en: "To rejected", ru: "Отклонить" }
          - key: DONE
            name: { en: "DONE", ru: "DONE" }
            icon: stop
            color: '#000000'
            next:
                - stateKey: TODO
                  name: { en: "TODO", ru: "TODO" }
                - stateKey: REJECTED
                  name: { en: "To rejected", ru: "Отклонить" }
          - key: REJECTED
            name: { en: "Rejected", ru: "Отклонена" }
            icon: close
            color: '#FF5722'
            next:
                - stateKey: TODO
                  name: { en: "TODO", ru: "TODO" }
                - stateKey: DONE
                  name: { en: "DONE", ru: "DONE" }
    - key: TASK.NEW-FEATURE
      name: { en: "New feature", ru: "Новая функция" }
      isApp: false
      isAbstract: false
    - key: TASK.UX-UI
      name: { en: "UX/UI", ru: "UX/UI" }
      isApp: false
      isAbstract: false
    - key: TASK.CONFIGURATION
      name: { en: "Configuration", ru: "Конфигурация" }
      isApp: false
      isAbstract: false
    - key: TASK.DEFECT
      name: { en: "Defect", ru: "Дефект" }
      isApp: false
      isAbstract: false
```

Request example:
```json
{  
  "selector":"ext-common-entity/xm-widget-tasks",
  "name":"Tasks",
  "config":{  
    "rootTypeKey":"TASK"
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Entities list

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-entities.png" width="800">

* selector key - `ext-common-entity/xm-widget-entities-list`
* `entities` - tag contains array with configuration for each entity 
  * `typeKey` - entity key from [Entity Specification](how-to-specify-domain-objects)
  * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax) without `typeKey` field.
  * `name` - entity localized name via map structure. For example: `{ "en": "Cars", "ru": "Машины" }`
  * `fastSearch` - Fast Search functionality used to speed up entities selection on the widget page
    * `name` - name of searchable section
    * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax)
  * `fields` - tag contains array with displayed fields
    * `field` - name of general entity or `dataSpec` parameters. For example: `name`, `description`, `data.vin`, etc.
    * `title` - column localized name via map structure
    * `action` - container for the action button configuration
      * `name` - action button localized name via map structure
      * `functionKey` - LEP function name with action logic

Request example:
```json
{
    "id": 1152,
    "selector": "ext-common-entity/xm-widget-entities-list",
    "name": "Entities list",
    "config": {
      "entities": [
        {
          "typeKey": "APPLICATION",
          "name": {
            "en": "My Applications"
          },
          "fields": [
            {
              "field": "name",
              "title": {
                "en": "Name"
              }
            },
            {
              "field": "stateKey",
              "title": {
                "en": "State"
              }
            },
            {
              "field": "startDate",
              "title": {
                "en": "Created"
              }
            },
            {
              "action": {
                "functionKey": "START-TEST",
                "name": {
                  "en": "Start test"
                }
              }
            }
          ]
        }
      ]
    },
    "isPublic": false,
    "dashboard": {
      "id": 1102
    }
  }
```

#### Widget Available offerings

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-available-offerings.png" width="800">

* selector key - `ext-common-entity/xm-widget-available-offerings`
* `query` - search query based on [Query Syntax](how-to-use-query-string-syntax)
* `functionKey` - alternative option to search available offerings through the LEP function call. It should be used without `query`. LEP function could implement business logic: exclude already ordered offerings, provisioning, charging, etc.
* `action` - container for the action button configuration
  * `enabled` - `true` to show action button (default value is `false`)
  * `name` - action button localized name via map structure
  * `functionKey` - LEP function name with action logic

Request example:
```json
{  
  "selector":"ext-common-entity/xm-widget-available-offerings",
  "name":"Job profiles",
  "config":{  
    "query":"typeKey:JOB-PROFILE AND stateKey:NEW"
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Lots

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-lots.png" width="800">

* selector key - `xm-widget-lots`

Request example:
```json
{  
  "selector":"xm-widget-lots",
  "name":"Lots",
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```

#### Widget Chartist line

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-chartist-line.png" width="440">

* selector key - `ext-common-entity/xm-widget-chartist-line`
* `name` - name of chart list
* `size` - count of points by X coordinates
* `series` - tag contains array with configuration for each chart line block (Limitation: it implemented only for one series)
  * `name` - name of chart line block
  * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax). Total count header of query uses.
  * `sort` - is used to sort the data by field in ascending or descending order
  * `labelSelector` -  data selector for the labels - X coordinates labels
  * `seriesSelector` - data selector for the values - Y values
* `options` - tag contains array with configuration params specified for Chartist Line chart
  * `axisX` - options for X-Axis
    * `offset` - the offset of the labels to the chart area
    * `position` - the position where labels are placed. Can be set to `start` or `end` where `start` is equivalent to left or top on the vertical axis and `end` is equivalent to right or bottom on the horizontal axis.
    * `labelOffset` - allows correcting label positioning on this axis by positive or negative x and y offset. `{ x: -20, y: 0 }`
    * `showLabel` - if labels should be shown or not
    * `showGrid` - if the axis grid should be drawn or not
    * `labelInterpolationFnc` - interpolation function that allows you to intercept the value from the axis label
    * `type` - set the axis type to be used to project values on this axis. If not defined, Chartist.StepAxis will be used for the X-Axis, where the ticks option will be set to the labels in the data and the stretch option will be set to the global fullWidth option. This type can be changed to any axis constructor available (e.g. Chartist.FixedScaleAxis), where all axis options should be present here.
  * `axisY` - options for Y-Axis
    * `offset` - the offset of the labels to the chart area
    * `position` - the position where labels are placed. Can be set to `start` or `end` where `start` is equivalent to left or top on the vertical axis and `end` is equivalent to right or bottom on the horizontal axis.
    * `labelOffset` - allows correcting label positioning on this axis by positive or negative x and y offset. `{ x: 0, y: 0 }
    * `showLabel` - if labels should be shown or not
    * `showGrid` - if the axis grid should be drawn or not
    * `labelInterpolationFnc` - interpolation function that allows you to intercept the value from the axis label
    * `type` - set the axis type to be used to project values on this axis. If not defined, Chartist.AutoScaleAxis will be used for the Y-Axis, where the high and low options will be set to the global high and low options. This type can be changed to any axis constructor available (e.g. Chartist.FixedScaleAxis), where all axis options should be present here.
    * `scaleMinSpace` - this value specifies the minimum height in pixel of the scale steps
    * `onlyInteger` - use only integer values (whole numbers) for the scale steps
  * `width` - specify a fixed width for the chart as a string (i.e. '100px' or '50%')
  * `height` - specify a fixed height for the chart as a string (i.e. '100px' or '50%')
  * `showLine` - if the line should be drawn or not
  * `showPoint` - if dots should be drawn or not
  * `showArea` - if the line chart should draw an area
  * `areaBase` - the base for the area chart that will be used to close the area shape (is normally 0)
  * `lineSmooth` - specify if the lines should be smoothed. This value can be true or false where true will result in smoothing using the default smoothing interpolation function Chartist.Interpolation.cardinal and false results in Chartist.Interpolation.none. You can also choose other smoothing / interpolation functions available in the Chartist.Interpolation module, or write your own interpolation function. Check the examples for a brief description.
  * `low` - overriding the natural low of the chart allows you to zoom in or limit the charts lowest displayed value
  * `high` - overriding the natural high of the chart allows you to zoom in or limit the charts highest displayed value
  * `chartPadding` - Padding of the chart drawing area to the container element and labels as a number or padding object `{top: 5, right: 5, bottom: 5, left: 5}`
  * `fullWidth` - when set to true, the last grid line on the x-axis is not drawn and the chart elements will expand to the full available width of the chart. For the last label to be drawn correctly you might need to add chart padding or offset the last label with a draw event handler.
  * `reverseData` - if true the whole data is reversed including labels, the series order as well as the whole series data arrays.
  * `classNames` - override the class names that get used to generate the SVG structure of the chart object `{ chart: 'ct-chart-line', label: 'ct-label', labelGroup: 'ct-labels', series: 'ct-series', line: 'ct-line', point: 'ct-point', area: 'ct-area', grid: 'ct-grid', gridGroup: 'ct-grids', vertical: 'ct-vertical', horizontal: 'ct-horizontal', start: 'ct-start', end: 'ct-end' }`

Request example:
```json
{  
  "selector":"ext-common-entity/xm-widget-chartist-line",
  "name":"Donation Statistic",
  "config":{  
    "size":8,
    "series":[  
      {  
        "name":"Donation",
        "query":"typeKey:'DONATION'",
        "sort":"data.donationDate,desc",
        "labelSelector":"data.donationDate",
        "seriesSelector":"data.dailyDonation"
      }
    ],
    "options":{  
      "axisY":{  
        "showGrid":true,
        "offset":40
      },
      "axisX":{  
        "showGrid":false
      },
      "low":0,
      "high":100,
      "showPoint":true,
      "height":"310px"
    }
  },
  "isPublic":false,
  "dashboard":{  
    "id":951
  }
}
```