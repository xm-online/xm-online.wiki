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

## Private UI Specification
 After this, go to the **Specification** tab and choose **Private UI Specification**. There you should fill scope names as it shown on the **Example** chapter and click on the **Validate** button as it shown on the Picture below.
![](https://github.com/xm-online/xm-online/blob/4f5b23e9a1118132276e78d03fa698dc76f116de/assets/img/wiki/XM-scopes.png)
Then, you should click on the **Update Private UI Specification** and scopes will be saved.

## Example
    client:
        scopes:
            - your_scope_customer:USER-PROFILE
            - your_scope_field:LOCATION
            - your_scope_customer:PHOTO-CHANGE
            - your_scope_service:CALL-FUNCTION
            - <any other scopes>

## Scopes autocompletion
Then, you should go to the **Client Management** tab, click on the **Edit** button opposite required user and start to fill in **Add Scope** field. All scopes which we set earlier will suggesting to you as it shown on the Picture below.

![](https://github.com/xm-online/xm-online/blob/4f5b23e9a1118132276e78d03fa698dc76f116de/assets/img/wiki/XM-autoselection.png)