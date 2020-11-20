## General information
To manage the Application section of the interface, you will mainly use `applications.config` section of the config file.

## Entities
`application.config.entities` contains an array of specifications, each item corresponding to one entity.
An entity spec is a combination of the following fields:
* `typeKey` (required) - entity key
* `fields`
* `attachments`
* `locations`
* `links`
* `noData`
* `addButtonPermission` - privilege key that will be checked for current user role for check permission to add new entity. If value given and user haven't described permission, add button in current entities list won't be shown.
* `editButtonPermission` - like `addButtonPermission` but for edit button in entity details page.

Below we will describe them in detail.

### fields
An array of field specifications.
If provided, this will override table fields displayed at `/application/ENTITY_KEY`.

**Format**
* `field` - string/required, path telling how to get to the entity object property. 
* `title` - translation object
* `hiddenTitle` - boolean, if true will hide the column title
* `func` - string, must be a valid javascript return statement. Will be used to converting field value to a string
* `action` - ActionOptions interface. Shows a function button in the table cell. If `field` is provided, both the text and the button will be shown.
  * `name` - text on the button
  * `functionKey` - by `functionKey` the app will fetch back-end part of the function spec to call the function. 
  * `handler` - ??
  * `actionCondition` - ??
* `actions`: array of action specifications. This only can be used in a field with `field` property defined as "action". This field will show a dropdown menu with actions list
  * `name` - text on the button
  * `functionKey` - by `functionKey` the app will fetch back-end part of the function spec to call the function. 
  * `handler` - ??
  * `actionCondition` - ??
  * `privilege` - string[], array of user priviledges that allow to show this particular action in the list
* `actionsListPrivileges` - string[], array of user priviledges that allow to show the actions dropdown menu
* `sortable` - boolean, whether to show sorting button for the field or not. 
* `useKeyword` - boolean. By default, `field` property is used as sorting key. If `useKeyword` is true, sorting key will be `{field}.keyword`.

### attachments
Specifies how entity attachments will be shown at `/application/ENTITY_KEY/{entity_id}`.

**Format**
* `view` - string. If the value is "list", a list (table) view will be used instead of default tiles.
* `noData` - translation object, text to display when the list is empty.

### locations
Specifies how entity locations, if supported, will be shown at `/application/ENTITY_KEY/{entity_id}`.

**Format**
* `noData` - translation object, text to display when the list is empty.

### links
Specifies how entity links will be shown at `/application/ENTITY_KEY/{entity_id}`.

**Format**
* `items` - array of link specification, each one refers to a link type. Each item may contain:
  * `typeKey` - string/required, key of the link type
  * `fields` - array of field specifications, each supports `field`, `title` and `func`. See `applications.config.entities.fieds` above for details.

### noData
translation object, text to display when the list is empty.

### Example UI cfg (applciation part)
```yml
applications:
    config:
        entities:
            - typeKey: 'DOCUMENT'
              fields:
                - field: data.name
                  title: { "en": "Name", "uk": "Код" }
                  sortable: false
                - field: stateKey
                  title: { "en": "State", "uk": "Статус" }
              links:
                  items:
                     - typeKey: 'DOCUMENT_TO_COMPANY'
                       fields: 
                         - field: name
                           title: { "en": "Name", "uk": "Код" }
                         - field: stateKey
                           title: { "en": "State", "uk": "Статус" }
            - typeKey: 'CUSTOMER'
              attachments:
                  view: 'list'
              fields:
                - field: name
                  title: { "en": "Name", "uk": "Назва" }
                - field: startDate
                  title: { "en": "Created", "uk": "Створено" }
                  sortable: false
```