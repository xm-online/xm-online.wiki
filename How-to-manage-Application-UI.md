# General information
To manage the Application section of the interface, you will mainly use applications.config section of the config file.

## Entities
`application.config.entities` contains an array of specifications, each item corresponding one entity.
An entity spec is a combination of the following fields:
* `typeKey` (required) - entity key
* `fields`
* `attachments`
* `locations`
* `links`
* `noData`

Below we will describe them in details.

### fields
Array of field specifications.
If provided, this will override table fields displayed at `/application/ENTITY_KEY`.

**Format**
* `field` - string/required, path telling how to get to the entity object property. 
* `title` - translation object
* `hiddenTitle` - boolean, if true will hide the column title

* `func` - string, must be a valid javascript return statement. Will be used to convert field value to string
* `action`?: ActionOptions ??
* `actions`?: ActionsOptions[] ??
* `actionsListPrivileges`?: string[],
* `sortable` - boolean, whether to show sorting button for the field or not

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
  * `fields` - array of field specifications, see above (TODO link)

### noData
translation object, text to display when the list is empty.
