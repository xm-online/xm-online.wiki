## How to configure private settings

The Private settings configuration file starts with the --- and then contains different configuration elements:

`---`

`...`

`...`
## Private settings configuration
First step for further private settings configuration is to add permission, that will give ability to _edit_ private configs and _see_ scope autocompletion: 

`CONFIG.CLIENT.WEBAPP.GET_LIST.ITEM`

Then, configuration elements can be added to the 

`/config/tenants/TENANT/webapp/settings-private.yml`.

## Example
    client:
        scopes:
            - your_scope_customer:USER-PROFILE
            - your_scope_field:LOCATION
            - your_scope_customer:PHOTO-CHANGE
            - your_scope_service:CALL-FUNCTION
            - <any other scopes>
