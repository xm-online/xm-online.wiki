# How to specify domain objects

## Main concept
Domain Objects is the main feature of the XM⌃online 2 that allows users to configure different Business Entities from any Domain area without development. This was made possible by an Entity Specification `yaml` file.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-entity-specification-model.png">

## Specification elements
### Root element and types

The file starts with the `---` and then contains `types` element:
```yaml
---
types:
    - ...
    - ...
```

* `key` - contains a unique entity type identification. There is a convention for it: 
  * all letters written in capitals (upper case) 
  * with `-` between words. 
There is inheritance functionality between entity type. A `.` can be used to identify it. The example shows that `ACCOUNT.ADMIN` inherits data, functions, attachments, calendars, links, locations, ratings, states, tags and comments specification from the `ACCOUNT` type.

```yaml
types:
    - key: ACCOUNT
      ...
    - key: ACCOUNT.ADMIN
      ...
```
* `name` - see at [Names](#names)
* `pluralName` - see at [Names](#names). This name will be used in menu and application card.
* `isApp` - tag used to identify that this entity type will be shown as Application in the menu:

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-menu-applications.png" width="145">

* `isAbstract ` tag uses to identify that this entity type will not have real Domain Objects.
* `isAvatarEnabled` tag uses to identify that this entitis will have avatart or not.
* `fastSearch` - see at [Fast Search](#fast-search)
* `icon` - name of Google material system icon [https://material.io/icons/](https://material.io/icons/).
* `dataSpec` and `dataForm` tags - used for the entity data specification and visualization. `form-playground` page can be used in Administration panel for experiments and testing of the available functionality.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-form-playground.png" width="800">

### Fast Search
Fast Search functionality used to speed up entities selection on the application page:

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-fast-search.png" width="800">

Example:
```yaml
      fastSearch:
          - query: typeKey:ACCOUNT* AND NOT stateKey:RETIRED
          - query: typeKey:ACCOUNT* AND stateKey:NEW
            name: { en: "New", ru: "Новые" }
          - query: typeKey:ACCOUNT* AND stateKey:ACTIVE
            name: { en: "Active", ru: "Активные" }
```

* `query` - search query based on [Query Syntax](how-to-use-query-string-syntax).
* `name` - see at [Names](#names). Query will be interpreted as 'All', if name will not defined.

### Names
Localized name via map structure. Example:
```yaml
      name: { en: "Account", ru: "Учетная запись" }
```

* key - is [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code.
* value - localized name.

### Functions
Functions block with a list of available extensions on the Entity detail block.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-functions.png" width="800">

Example:
```yaml
      functions:
          - key: ACCOUNT.REDEEM-VOUCHER
            name: { en: "Redeem Voucher", ru: "Погасить Ваучер" }
            inputSpec: |
                      {
                          "type": "object",
                          "properties": {
                                "attemptedDate": {
                                    "title": "Attempted Date",
                                    "type": "string"
                                },
                                "isSuccess": {
                                    "title": "Is Success",
                                    "type": "boolean"
                                },
                                "voucherSerial": {
                                    "title": "Voucher Serial",
                                    "type": "string"
                                },
                                "enteredSecret": {
                                    "title": "Entered Secret",
                                    "type": "string"
                                }
                            }
                      }
          - key: ACCOUNT.EXTRACT-LINKEDIN-PROFILE
            name: { en: "Extract LinkedIn profile", ru: "Получить LinkedIn профиль" }
            allowedStateKeys:
                - VERIFIED
                - ACTIVE
            inputSpec: |
                         {
                             "type": "object",
                             "title": "functionContext",
                             "properties": {
                                 "linkedInProfileUrl": { "type": "string", "title": "LinkedIn profile URL" },
                             }
                         }
            contextDataSpec: |
...
```

* `key` - contains a unique function type identification. The convention is the same as for the type `key`.
* `name` - see at [Names](#names)
* `actionName` - action button name for the default logic. See at [Names](#names)
* `allowedStateKeys` - list with allowed state keys. Allowed for all states if not specified. Example:
* `inputSpec` and `inputForm` tags - used for the function input parameters specification and visualization. `form-playground` page can be used in Administration panel for experiments and testing of the available functionality.
* `contextDataSpec` and `contextDataForm` tags - used for the function context specification and visualization. `form-playground` page can be used in Administration panel for experiments and testing of the available functionality.

### Attachments
Attachments block with a list of available attached content on the Entity detail block.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-attachments.png" width="800">

Example:
```yaml
      attachments:
          - key: DAMAGE.PHOTO
            name: { en: "Damage photo", ru: "Фотография повреждения" }
            contentTypes:
                - 'image/gif'
                - 'image/jpeg'
                - 'image/png'
                - 'image/tiff'
```

* `key` - contains unique attachment type identification. The convention is the same as for the type `key`.
* `name` - see at [Names](#names)
* `contentTypes` - a list of acceptalbe content types. Logic is not implemented!
* `max` - maximum count of attachmants with this type. Logic is not implemented!
* `size` - maximum size for one attachment. Logic is not implemented!

### Calendars
Calendars block on the Entity detail block.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-calendars.png" width="800">

Example:
```yaml
      calendars:
          - key: RESOURCE.CHARGING-STATION.RESERVATION
            name: { en: "Reservation", ru: "Резервация" }
            events:
                - key: EVENT1
                  name: { en: "Reservation", ru: "Резервация" }
```

### Links
Links block to the Entity detail block.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-links.png" width="800">

Example:
```yaml
      links:
          - key: PRODUCT.RENT-CAR.CAR
            builderType: SEARCH
            name: { en: "Car", ru: "Автомобиль" }
            icon: directions_car
            typeKey: RESOURCE.CAR
            max: 10
          - key: PRODUCT.RENT-CAR.PRODUCT-OFFERING
            builderType: SEARCH
            name: { en: "Car", ru: "Автомобиль" }
            icon: local_offer
            typeKey: PRODUCT-OFFERING
            max: 10
...
      links:
          - key: PRODUCT-OFFERING.RATE-PLAN.PRICE
            builderType: NEW
            name: { en: "Price", ru: "Цена" }
            icon: local_offer
            typeKey: PRICE
            max: 10
```

* `key` - contains unique link type identification. The convention is the same as for the type `key`.
* `name` - see at [Names](#names)
* `backName` - see at [Names](#names) for the back entity link displaying and naming
* `builderType` - could be:
  * `SEARCH` - search with entity selection popup will be shown.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-links-search.png" width="800">

  * `NEW` - then Add new entity popup will be shown.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-links-new.png" width="800">

* `icon` - name of Google material system icon [https://material.io/icons/](https://material.io/icons/).
* `typeKey` - reference to the root type of other entities. It is the same for hierarchy implementation.
* `max` - maximum count of links with this type. Logic is not implemented!

### Locations
Locations block on the Entity detail block.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-locations.png" width="800">

Example:
```yaml
      locations:
          - key: RESOURCE.CAR.CURRENT-LOCATION
            name: { en: "Current location", ru: "Текущее местоположение" }
            max: 1
```

* `key` - contains a unique location type identification.The convention is the same as for the type `key`.
* `name` - see at [Names](#names)
* `max` - maximum count of locations with this type. Logic not implemented!

### Ratings
Ratings block on the Entity detail block in the entity main information.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-ratings.png" width="800">

Example:
```yaml
      ratings:
          - key: NEW-RATING
            name: { en: "5STARS rating", ru: "Рейтинг 5 звезд" }
            style: 5STARS
            votes: 1
```

* `key` - contains a unique location type identification. The convention is the same as for the type `key`.
* `name` - see at [Names](#names)
* `style` - rating style:
  * `5STARS` - 5 Stars rating.
  * `THUMB-UP` - Thumb up rating. Logic not implemented!
  * `THUMB-DOWN` - Thumb donw rating. Logic not implemented!
* `votes` - maximum count of votes with this type from one user. Logic not implemented!

### States
Entity state and next states block on the Entity detail block in Functions.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-states.png" width="800">

Example:
```yaml
      states:
          - key: NEW
            name: { en: "New", ru: "Новый" }
            icon: fiber_new
            color: '#FFEB3B'
            next:
                - stateKey: AVAILABLE
                  name: { en: "Make available", ru: "Сделать доступной" }
                - stateKey: RETIRED
                  name: { en: "Retire", ru: "Удалить" }
          - key: AVAILABLE
            name: { en: "Available", ru: "Доступный" }
            icon: check_box_outline_blank
            color: '#CDDC39'
            next:
                - stateKey: RESERVED
                  name: { en: "Reserve", ru: "Зарезервировать" }
                - stateKey: RETIRED
                  name: { en: "Retire", ru: "Удалить" }
                - stateKey: SERVICE-REQUIRED
                  name: { en: "Service required", ru: "Требуется обслуживание" }
          - key: RESERVED
            name: { en: "Reserved", ru: "Зарезервированный" }
            icon: check_box
            color: '#8BC34A'
            next:
                - stateKey: AVAILABLE
                  name: { en: "Make available", ru: "Сделать доступной" }
                - stateKey: IN-USE
                  name: { en: "Start to use", ru: "Начать использовать" }
          - key: IN-USE
            name: { en: "In use", ru: "В использовании" }
            icon: play_arrow
            color: '#4CAF50'
            next:
                - stateKey: AVAILABLE
                  name: { en: "Make available", ru: "Сделать доступной" }
          - key: RETIRED
            name: { en: "Retired", ru: "Удаленный" }
            icon: stop
            color: '#000000'
          - key: SERVICE-REQUIRED
            name: { en: "Service required", ru: "Требуется обслуживание" }
            icon: report
            color: '#FF9800'
            next:
                - stateKey: AVAILABLE
                  name: { en: "Make available", ru: "Сделать доступной" }
                - stateKey: IN-SERVICE
                  name: { en: "In service", ru: "На обслуживание" }
          - key: IN-SERVICE
            name: { en: "In service", ru: "На обслуживание" }
            icon: report
            color: '#FFC107'
            next:
                - stateKey: AVAILABLE
                  name: { en: "Make available", ru: "Сделать доступной" }
                - stateKey: RETIRED
                  name: { en: "Retire", ru: "Удалить" }
```

* `key` - contains a unique state type identification for entity. The convention is the same as for the type `key`.
* `name` - see at [Names](#names)
* `icon` - name of Google material system icon [https://material.io/icons/](https://material.io/icons/).
* `color` - hexidecimal color for the state on screen.
* `next` - list of allowed states for transition.
  * `stateKey` - next entity state key for transition.
  * `name` - see at [Names](#names)

### Tags
Tags block of the Entity detail section in the entity main information.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-tags.png" width="800">

Example:
```yaml
      tags:
          - key: DEFAULT
            name: { en: "", ru: "" }
```

* `key` - contains a unique tag type identification for entity. `DEFAULT` only available right now.
* `name` - see at [Names](#names)

### Comments
Comments block on the Entity detail block.

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-comments.png" width="800">

Example:
```yaml
      comments:
          - key: DEFAULT
            name: { en: "Comments", ru: "Комментарии" }
```

* `key` - contains unique comment type identification for entity. `DEFAULT` only available right now.
* `name` - see at [Names](#names)

## Example
```yaml
---
types:
    - key: ACCOUNT
      name: { en: "Account", ru: "Учетная запись" }
      isApp: true
      isAbstract: true
      icon: account_balance_wallet
    - key: ACCOUNT.ADMIN
      name: { en: "Admin", ru: "Администратор" }
      isApp: false
      isAbstract: false
    - key: ACCOUNT.DONOR
      name: { en: "Donor",  ru: "Донор" }
      isApp: false
      isAbstract: false
      links:
          - key: ACCOUNT.DONOR.BLOOD-DONATION
            builderType: NEW
            name: { en: "Blood donation", ru: "Сдача крови" }
            icon: favorite_border
            typeKey: BLOOD-DONATION
    - key: BLOOD-DONATION
      name: { en: "Blood donation", ru: "Сдача крови" }
      isApp: true
      isAbstract: false
      icon: favorite
      dataSpec: |
                {
                    "type": "object",
                    "properties": {
                        "bloodType": {
                            "title": "Blood Type",
                            "type": "string",
                            "enum": [
                                "1+",
                                "1-",
                                "2+",
                                "2-",
                                "3+",
                                "3-",
                                "4+",
                                "4-"
                            ]
                        },
                        "donationDate": {
                            "title": "Donation Date",
                            "type": "string",
                            "format": "date"
                        }
                    },
                    "required": [
                        "bloodType"
                    ]
                }
      dataForm: |
    - key: BLOOD-DONATION-DAILY
      name: { en: "Blood donation daily", ru: "Сдача крови дневная" }
      isApp: true
      isAbstract: false
      icon: donut_small
      dataSpec: |
                {
                    "type": "object",
                    "properties": {
                        "dailyDonation1Plus": {
                            "title": "Daily Donation 1+",
                            "type": "number"
                        },
                        "dailyDonation1Minus": {
                            "title": "Daily Donation 1-",
                            "type": "number"
                        },
                        "dailyDonation2Plus": {
                            "title": "Daily Donation 2+",
                            "type": "number"
                        },
                        "dailyDonation2Minus": {
                            "title": "Daily Donation 2-",
                            "type": "number"
                        },
                        "dailyDonation3Plus": {
                            "title": "Daily Donation 3+",
                            "type": "number"
                        },
                        "dailyDonation3Minus": {
                            "title": "Daily Donation 3-",
                            "type": "number"
                        },
                        "dailyDonation4Plus": {
                            "title": "Daily Donation 4+",
                            "type": "number"
                        },
                        "dailyDonation4Minus": {
                            "title": "Daily Donation 4-",
                            "type": "number"
                        },
                        "donationDate": {
                            "title": "Donation Date",
                            "type": "string",
                            "format": "date"
                        }
                    }
                }
      dataForm: |
```

## File location
Default file location is `/config/tenants/{tenantName}/entity/xmentityspec.yml` where `{tenantName}` - is name of tenant like XM
Entity specification cab be spitted by different files.
Every file should be valid entity specification with with `<any name>.yml`, and should located in `/config/tenants/{tenantName}/entity/xmentityspec` folder.

## Example

For example we create three files:
Main entity specification `/config/tenants/{tenantName}/entity/xmentityspec.yml`
```yaml
types:
    - key: A
      name: { en: "A" }
      isApp: true
    - key: D
      name: { en: "D" }
      isApp: true
```

And two additional specification:


`/config/tenants/{tenantName}/entity/xmentityspecs/firstFile.yml`
```yaml
types:
    - key: B
      name: { en: "B" }
      isApp: true
    - key: C
      name: { en: "C" }
      isApp: true
```

`/config/tenants/{tenantName}/entity/xmentityspecs/secondFile.yml`
```yaml
types:
    - key: E
      name: { en: "E" }
      isApp: true
```

In this case we will have in memory equivalent of next specification:
```yaml
types:
    - key: A
      name: { en: "A" }
      isApp: true
    - key: B
      name: { en: "B" }
      isApp: true
    - key: C
      name: { en: "C" }
      isApp: true
    - key: D
      name: { en: "D" }
      isApp: true
    - key: E
      name: { en: "E" }
      isApp: true
```

