# How to manage UI
## General configuration

The UI configuration file starts with the `---` and then contains configuration elements:
```yaml
---
...
...
```
### Logotype and favicon

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-logo-url.png" width="800">

* `logoUrl` - tag contains a sting with the URL of the logotype image. Possible values:
  * An absolute URL - points to another web site (like `'http://www.example.com/image.gif'`)
  * A relative URL - points to a file within a web site (like default `'../assets/img/logo-xm-online.png'`)
  * A inline image - base64-encoded (like `'data:image/png;base64,...'`)
* `favicon` - tag contains a sting with the URL (a favicon also known as a shortcut icon, website icon, tab icon, URL icon, or bookmark icon).

Example:
```yaml
logoUrl: '../assets/img/logo-xm-online.png'
favicon: http://xm.test.xm-online.com.ua/assets/img/logo-xm-online.png
```

### Name

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-name.png" width="800">

* `name` - tag contains a sting with the name.

Example:
```yaml
name: XM^online
```
### Theme

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-theme.png" width="800">

* `themeStrategy` - tag contains a strategy the UI visualisation. Possible values:
  * `THEME` - default value and mean that in the `theme` tag a color name will be defined.
  * `TENANT_ONLY` - mean that in the `theme` tag a css file name will be defined.
* `theme` - tag contains a sting with a color name or a css file name. Possible values of colors:
  * `red`
  * `pink`
  * `purple`
  * `deep-purple`
  * `indigo`
  * `blue`
  * `light-blue`
  * `cyan`
  * `teal` - default value
  * `green `
  * `light-green`
  * `lime`
  * `yellow`
  * `amber`
  * `orange`
  * `deep-orange`
  * `brown`

Example:
```yaml
themeStrategy: TENANT_ONLY
theme: css
```
### Languages

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-langs.png" width="800">

* `lang` - tag contains an array of supported languages based on the [ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). A first element of the array will be a default language.

Example:
```yaml
langs:
    - en
    - ru
```

### Social configuration

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-social-configuration.png" width="800">

* `social` - tag contains a list of configuration objects for social networks for the sign-up and sign-in.
  * `providerId` - a provider identification, it's can be the name of the provider (`facebook`, `google` etc)..
  * `icon` - a container for the social button configuration.
    * `style` - button style based on the [awesome font](https://fontawesome.com/).
    * `class` - button classes.

[UAA side configuration](https://github.com/xm-online/xm-online/wiki/How-to-configure-UAA#external-authentifcation-configuration)

Example:
```yaml
social:
    - providerId: google
      icon:
          style: 'fab fa-google-plus-g'
          class: 'btn btn-just-icon btn-google'   
```

### Hide remember me (deprecated)

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-hide-remember-me.png" width="800">

* `hideRememberMe` - hide Remember Me on the sign-in widget (`false` - default value).

Example:
```yaml
hideRememberMe: true
```
### Idle time for logout

* `idleLogout` - tag contains user idle time in seconds. After the time is expired the system logs out user.

Example:
```yaml
idleLogout: 3600
```

### Default layout

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-default-layout.png" width="800">

* `defaultLayout` - container for the first-page layout configuration with widgets.
  * [more about layout](https://github.com/xm-online/xm-online/wiki/How-to-manage-dashboards#changing-dashboard-layout)
  * [more about widgets](https://github.com/xm-online/xm-online/wiki/How-to-manage-dashboards#widgets)

Example:
```yaml
defaultLayout:
    - class: row
      content:
        - class: 'col-sm-6'
          widget:
              selector: 'ext-common/xm-widget-welcome'
              config:
                  imageSrc: "<url>"
                  title: 'New title test hazel'
                  subtitle: 'New sub title test hazel'
        - class: 'col-sm-6'
          widget:
              selector: 'ext-common/xm-widget-sign-in-up'
              config:
                  signUpEnabled: true
                  signUpStrategy: 
                    - EMAIL_STRATEGY
                    - LOGIN_STRATEGY
                  privacyAndTermsEnabled: true
                  privacyAndTerms: { "en": "<url>"}
```

### Default dashboard

* `defaultDashboard` - tag contains a dashboard ID or slug and after success sign-in user will be redirected to this dashboard first.

Example:
```yaml
defaultDashboard: 941
```
or

```yaml
defaultDashboard: 'default'
```

### Google API key for Google Maps

* `googleApiKey` - tag contains a Google API key to use it for Google Maps. If tag not defined, then Google Maps JavaScript will not be loaded on the page. If tag conatains emtpy string, then Google Maps will work in development mode.

Example:
```yaml
googleApiKey:
```

### Icons in the Applications menu

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-icons-in-menu.png" width="145">

* `iconsInMenu` - shows icons in the Applications menut (`false` - default value).

Example:
```yaml
iconsInMenu: true 
```

### Notifications

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ui-config-notifications.png" width="800">

* `notifications` - container for notifications configuration.
  * `resourceUrl` - a URL to select notification elements.
  * `redirectUrl` - a redirect URL for the 'View all' link.
  * `labelPath` - a object attribute path that will be used to show notification information.
  * `initialState` - initial entity state to show it as notification.
  * `changeStateName` - the new state that an entity will be changed when viewed.
  * `changeStateFunction` - function name, function to call to mark it as read
  * `showAsHtml` - shows notification information as HTML content if `true`.
  * `showDate` - shows notification date if `true` (`startDate` from the entity).
  * `max` - maxim number of notifications in the list to show.
  * `autoUpdate` - a time period in milliseconds to call `resourceUrl`.
  * `autoUpdateEnabled` - enable periodically call of `resourceUrl` if `true`.
  * `preventNavigation` - prevents navigation to notification item if `true`.
  * `referenceTypeKeyPath` - path to get typeKey of related entity inside the notification object, used to navigate
  * `referenceIdPath` - path to get id of related entity inside the notification object, used to navigate
  * `privileges` - allows to specify privileges array to display notifications (if not set - uses as defaults: 'XMENTITY.SEARCH', 'XMENTITY.SEARCH.QUERY', 'XMENTITY.SEARCH.TEMPLATE')

Example:
```yaml
notifications: 
    resourceUrl: '/entity/api/_search/xm-entities?typeKey=&page=0&size=10&query=stateKey:TODO&sort=id,desc'
    redirectUrl: '/dashboard/notifications'
    labelPath: 'name'
    initialState: 'TODO'
    changeStateName: 'DONE'
    changeStateFunction: 'SET-READ'
    showAsHtml: true
    showDate: true
    max: 5
    autoUpdate: 1000000
    autoUpdateEnabled: true
    preventNavigation: true
    referenceTypeKeyPath: 'data.typeKey'
    referenceIdPath: 'data.id'
    privileges:
        - NOTIFICATION.BELL.CAN_VIEW
```

### Errors configuration

* `responseConfig` - container for API call responses configuration.
  * `responses` - container with responses configuration.
    * `code` - regular expraion to match error code from the response.
    * `codePath` - path to the error code from the response.
    * `status` - HTTP status code (0, 400, 404, 500).
    * `type` - type of message
      * `alert.danger` - red notification.
      * `alert.warning` - orange notification.
      * `swal.error` - sweet alert with error message.
      * `swal.warning` - sweet alert with wrarning message.
      * `validation` - validation error in the form.
      * `redirect` - navigate by redirectUrl.
      * `ignore` - ignore response.
    * `validationField` - if type validation it’s field to be invalid.
    * `validationFieldsExtractor` - if response contains many invalid fileds this item contains JavaScript function which should return the data in the format `{fieldPath: {type:”...”, value: “...”}}`
    * `outputMessage` - container with output message configuration.
      * `type` - type of output message
        * `TRANSLATION_KEY`
        * `TRANSLATION_KEY_PATH`
        * `MESSAGE_PATH`
        * `MESSAGE_OBJECT`
      * `value` - output message value. If type `*PATH` then value should contain path to the field (like `field.internalField.internalInternalField`. If type `*OBJECT` then value should contain internationalization object (like `{en: 'Eng text', ru: 'Rus text', 'uk': 'Ukr text'}`)
    * `condition` - item contains JavaScript function which should return boolean value as result.
    * `requestPathPattern` - optional parameter, regexp pattern to match request path
    * `redirectUrl` - optional parameter with URL redirect, for `redirect` and `swal.*` types only

Example:
```yaml
responseConfig: 
    responses:
      - code: 'error.internalServerError'
        codePath: error
        status: 500 
        type: 'alert.danger'
        validationField: data
        validationFieldsExtractor: >
                {
                    return { 
                        data: {
                            type: 'TRANSLATION_KEY',
                            value: 'ext-tenant.errors.error.order.already.exist'
                        }
                    }
                }
        outputMessage: 
             type: 'TRANSLATION_KEY'
             value: 'ext-tenant.errors.error.order.already.exist'
        condition: '{return rc.request.url !== 'uaa/api/account';}'
        redirectUrl: '/'
      - type: 'redirect'
        requestPathPattern: 'entity/api/functions/*'
        redirectUrl: '/dashboard/test'
        status: 400
```
### Search configuration

`search` element in UI configuration file contains a list of `patterns`. Each pattern contains:
* `regexp` - a regular expression to detect a pattern.
* `query` - search query prefix based on [Query Syntax](how-to-use-query-string-syntax) that will be concatenated with search field.
* `routerLink` - list with static segments of the final URL that will be used in navigation for each item in the search result.
* `fields` - tag contains an array with displayed fields
  * `field` - name of general entity or `dataSpec` parameters. For example: `name`, `description`, `data.vin`, etc.
  * `title` - column localized name via map structure

Example:
```yaml
search:
    patterns:
      - regexp: '[a-zA-Z][a-zA-Z]\d\d\d\d[a-zA-Z][a-zA-Z]'
        query: 'typeKey:"RESOURCE.CAR" AND data.registrationNumber:'
        routerLink: 
          - /dashboard
          - main
        fields:
          - field: name
            title: Name
          - field: typeKey
            title: { "en": "Type" }
          - field: description
            title: Description
```

### Dates formatting

`datesFormats` optional element in UI configuration file, contains an object of dates formats for each langs. It will override default dates display format. Lang key should be as property name and value should be given as a string. You can find all supported formats on [moment.js](https://momentjs.com/docs/#/displaying/)

Example:
```yaml
datesFormats:
    en: 'MM/DD/YYYY HH:mm'
    ru: 'DD.MM.YYYY HH:mm'
```

### Date-time picker for configurable forms

Date-time picker - is a xm ajfs custom widget that allows to add to the form date-time picker.
It has some configuration options, that can be specified in dataSpec and dataForm configurations.
`formatString` - allows to specify displayed date in moment.js formats.
`themeColor` - allows to specify accent color for picker (main material colors supported).
`floatLabel` - allows to specify where ther label shold be float or not (`always` or `never` if not spesifyed will be seted to auto).
`pickerType` - allow to specify picker type (`calendar`, `time` or `both`).

Example:
```yaml
{
  "key": "dataTimeExample",
  "type": "datetime-picker",
  "title": {"en": "Test title", "ru": "Тест титл"},
  "formatString": "DD-MM-YYYY HH:mm",
  "themeColor": "picker-indigo",
  "floatLabel": "always",
  "required": true,
  "pickerType": "calendar",
  "validationMessages": {
    "required": { "en": "This field is required", "ru": "Поле обязательное" }
  }
}
```
### Text section for configurable forms

This is widget for json form scheme, wich allows to render some text. It supports such features as translations, styles, custom class, track other fields to display depending on them values, string templating.

Example:
```yaml
{
  "key": "message3",
  "type": "text-section",
  "dynamicContent": {
    "trackKeys": {
      "keys": ["source1", "source2"],
      "hasValues": "true"
    },
    "value": {
      "en": "<span>No values in <strong>source1</strong> or <strong>source2</strong></span>",
      "ru": "<span>Нет значений для <strong>source1</strong> или <strong>source2</strong></span>"
    },
    "styles": {
      "color": "red"  
    }
  }
}
```

### Password Options and Configuration

It is possible to manage logic and appearance of setting up password fields. You can add specification to UAA section of configuration by model:

Example:
```yaml
publicSettings:
    passwordSettings:
        minLength: 9
        maxLength: 20
        pattern: "[0-9]+"
        patternMessage: 
            en: Password do not match rules
            ru: Пароль не соответствует правилам
```

### External services file uploader

It is JFS widget wich allows to upload file to some external servises (s3 for example) and get ID (or like) of uploaded file to use it later elsewer.
Now, it is still requiers FUNCTION to process multipart-form data and map response.
To get going with this witget you have to add it to JSF schemas:

Example:
```yaml
 {
   "key" : "s3Id",
   "title" : { "en": "Title for file field" },
   "type": "file-upload",
   "url": "/entity/api/functions/UPLOAD-FILE/upload"}
```

### "Powered by" section

It is possible to config "powered by" section for web app in UI config section. It will be displayed in the bottom part of sidenav bar of application. It can accept text, logo image, and redirect URL.

Example:
```yaml
 poweredBy:
    text: "Powered by:"
    redirectUrl: "http://google.com"
    imageUrl: "../assets/img/logo-xm-online.png"
```

### "Help page" configuration

It is possible to configure "Help page" if needed. This config provides link in top nav bar for not signed in users to the app help page or any other valid URL. Config accepts props to provide: multilang sources for help page title and markdown content, link text, link icon (from material icons set).

Example:
```yaml
 helpConfig:
    navLink:
        url: "/help"
        icon: "help"
        text: {"en": "Help page", "ru": "Страница помощи""}
    title: {"en": "Help page", "ru": "Страница помощи"}
    content: { "en": "/config/api/profile/webapp/public/help-en.md", "ru": "/config/api/profile/webapp/public/help-ru.md"}
```

### "Read-only" mode for configuration screens

It is possible to disable active buttons for configuration screens providing `readOnlyConfig` tag in UI cpecification. When tag is true, actions (except filters, sort, pagination, etc.) in Specifications, Roles Matrix and Roles Management screens will be blocked.

Example:
```yaml
readOnlyConfig: true
```