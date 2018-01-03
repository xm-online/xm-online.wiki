# How to manage dashboards
## Dashboards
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

### Changing dashboard layout
To change a new dashboard layout:
`PUT http://localhost:4200/dashboard/api/dashboards/` with JSON in the body.
```json
{
    "id": 951,
    "name": "Main",
    "owner": "89a08ed4-5e7a-4f00-b6db-73c8ee9a0d5f",
    "layout": {
	  "layout": [ <layout> ]
    },
    "isPublic": false
}
```
Layout object example:
```json
{
    "class": "row",
    "content": [ { "widget": 1001 } ]
},
{
    "class": "row",
    "content": [ { "class": "col-sm-6", "widget": 1002 }, { "class": "col-sm-6", "widget": 1003 } ]
}
```

## Widgets
### Adding new widgets
`POST http://localhost:4200/dashboard/api/widgets`
```json
{
  "selector": "<widget key>",
  "name": "<widget name>",
  "config": "<configuration>",
  "isPublic": false,
  "dashboard": {
    "id": <dashboard id>
  }
}
```
### Widgets configuration
#### Widget Stats

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-stats.png" width="800">

* selector key - `xm-widget-stats`
* `stats` tag contains array with configuration for each statistic block
  * `name` - name of statistic block
  * `color` - color of statistic block
  * `icon` - icon of statistic block based on [Google Material Icons](https://material.io/icons/)
  * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax). Total count header of query uses.

Request example:
```json
{
  "selector": "xm-widget-stats",
  "name": "Statistic",
  "config": {     
  	"stats": [
  	   { "name": "Active accounts", "color": "blue", "icon": "account_circle", "query": "typeKey:ACCOUNT* AND stateKey:ACTIVE" },
           { "name": "Cars in move", "color": "orange", "icon": "directions_car", "query": "typeKey:RESOURCE.CAR AND data.isMoving:true" },
           { "name": "Cars in service", "color": "red", "icon": "warning", "query": "typeKey:RESOURCE.CAR AND stateKey:'IN-SERVICE'" },
           { "name": "Charging stations", "color": "green", "icon": "ev_station", "query": "typeKey:'RESOURCE.CHARGING-POINT'" }
        ]
  },
  "isPublic": false,
  "dashboard": {
    "id": 951
  }
}
```

#### Widget General map

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-general-map.png" width="800">

* selector key - `xm-widget-general-map`
* `groups` - each groups will be present as button switcher with own visualization on the map
  * `name` - name of group of markers
  * `color` - hexidecimal color for marker pin on the map
  * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax). XM Entities locations of query uses.

Request example:
```json
{
  "selector": "xm-widget-general-map",
  "name": "Available cars",
  "config": {
    "groups": [
      {
        "name": "In use",
        "color": "#4CAF50",
        "query": "stateKey:'IN-USE' AND locations.typeKey:RESOURCE.CAR.CURRENT-LOCATION AND locations.longitude:* AND locations.latitude:*"
      }, {
        "name": "Available",
        "color": "#CDDC39",
        "query": "stateKey:AVAILABLE AND locations.typeKey:RESOURCE.CAR.CURRENT-LOCATION AND locations.longitude:* AND locations.latitude:*"
      }
    ]
  },
  "isPublic": false,
  "dashboard": {
    "id": 951
  }
}
```
#### Widget Weather

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-weather.png" width="400">

* selector key - `xm-widget-weather`
* `city` - city name geocoding

Request example:
```json
{
  "selector": "xm-widget-weather",
  "name": "Weather",
  "config": {     
  	"city": "Kiev, Ukraine"
  },
  "isPublic": false,
  "dashboard": {
    "id": 951
  }
}
```

#### Widget Clock

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-clock.png" width="400">

* selector key - `xm-widget-clock`

Request example:
```json
{
  "selector": "xm-widget-clock",
  "name": "Local time",
  "isPublic": false,
  "dashboard": {
    "id": 951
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
  "selector": "xm-widget-md",
  "name": "Some rich text",
  "config": {     
  	"content": "# Header",
  	"isEditable": true
  	},
  "isPublic": false,
  "dashboard": {
    "id": 951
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
  "selector": "xm-widget-active-calls",
  "name": "Active calls",
  "isPublic": false,
  "dashboard": {
    "id": 951
  }
}
```

#### Widget Tasks

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-tasks.png" width="800">

* selector key - `xm-widget-tasks`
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
  "selector": "xm-widget-tasks",
  "name": "Tasks",
    "config": {     
  	"rootTypeKey": "TASK"
  	},
  "isPublic": false,
  "dashboard": {
    "id": 951
  }
}
```

#### Widget Entities list

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-entities.png" width="800">

* selector key - `xm-widget-entities-list`
* trans - transliteration key, for example, "gateApp.xmEntity.name". If you don't specify transliteration key, system will use `title`

Request example:
```json
{
  "selector": "xm-widget-entities-list",
  "name": "Entities list",
  "config": {
    "entities": [
      {
        "typeKey": "RESOURCE.CAR",
        "name": { "en": "Cars", "ru": "Машины" },
        "fastSearch": [
          {
          "name": { "en": "In use", "ru": "В использовании" },
          "query": "stateKey:'IN-USE' AND locations.typeKey:RESOURCE.CAR.CURRENT-LOCATION AND locations.longitude:* AND locations.latitude:*"
          }
        ],
        "showFields": [
          {"name": "name", "title": "Name", "trans": ""},
          {"name": "data.vin", "title": "VIN", "trans": ""},
          {"name":"data.registrationNumber", "title": "Registration number", "trans": ""}
        ]
      },
      {
        "typeKey": "LOT.CAR",
        "name": { "en": "Lots", "ru": "Лоты" },
        "fastSearch": [
          {
          "name": { "en": "Bidding", "ru": "В торгах" },
          "query": "stateKey:'BIDDING'"
          }
        ],
        "showFields": [
          { "name": "name", "title": "Name", "trans": "" },
          { "name": "description", "title": "Description", "trans": "" },
          { "name": "data.lotCharacteristics.engineType", "title": "Engine type", "trans": ""  },
          { "name":"data.lotPrice", "title": "Price", "trans": ""  }
        ]
      }
    ]
  },
  "isPublic": false,
  "dashboard": {
    "id": 1251
  }
}
```

#### Widget Available offerings

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-available-offerings.png" width="800">

* selector key - `xm-widget-available-offerings`


Request example:
```json
{
   "selector": "xm-widget-available-offerings",
   "name": "Job profiles",
   "config": {
            "query": "typeKey:JOB-PROFILE AND stateKey:NEW"
        },
   "isPublic": false,
   "dashboard": {
            "id": 951
        }
}
```

#### Widget Lots

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-lots.png" width="800">

* selector key - `xm-widget-lots`

Request example:
```json
{
  "selector": "xm-widget-lots",
  "name": "Lots",
  "isPublic": false,
  "dashboard": {
    "id": 951
  }
}
```

#### Widget Chartist line

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-widget-chartist-line.png" width="440">

* selector key - `xm-widget-chartist-line`
* `name` - name of chart list
* `config` -  tag contains array with configuration parameters
  * `size` - count of points by X and Y coordinates
  * `series` - tag contains array with configuration for each chart line block
     * `name` - name of chart line block
     * `query` - search query based on [Query Syntax](how-to-use-query-string-syntax). Total count header of query uses.
     * `sort` - is used to sort the data by field in ascending or descending order
     * `labelSelector` -  chart range by field (Y coordinate) , syntax based on Range selector
     * `seriesSelector` - chart range by field (X coordinate) , syntax based on Range selector
  * `options` - tag contains array with configuration params specified for ValueAxis extensions
     * `axisY` - Returns Y coordinate of the axis. Can contain some parameters, such as showGrid, offset
     * `axisX` - Returns X coordinate of the axis. Can contain some parameters, such as showGrid, offset
     * `low` - Minimum value of the axis Y
     * `high` -  Maximum value of the axis Y
     * `showPoint` - This property is shown points on chart line. Boolean type
     * `height` - CSS height property

Request example:
```json
{
  "selector": "xm-widget-chartist-line",
  "name": "Blood Donation Statistic",
  "config": {
            "size": 8,
            "series": [
                {
                    "name": "Donation",
                    "query": "typeKey:'BLOOD-DONATION'",
                    "sort": "data.donationDate,desc",
                    "labelSelector": "data.donationDate",
                    "seriesSelector": "data.dailyDonation"
                }
            ],
            "options": {
                "axisY": {
                    "showGrid": true,
                    "offset": 40
                },
                "axisX": {
                    "showGrid": false
                },
                "low": 0,
                "high": 100,
                "showPoint": true,
                "height": "310px"
            },
  "isPublic": false,
  "dashboard": {
    "id": 951
  }
}
```