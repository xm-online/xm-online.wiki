# How to create new tenant

## Prerequisites

* [Install and run XM^online](https://github.com/xm-online/xm-online#xmonline-installation-using-docker)
* XM is a master tenant and it could be used to manage other tenants. To do this, add `RESOURCE.XM-TENANT` specification as follow:
```yaml
    - key: RESOURCE.XM-TENANT
      name: { en: "Tenant" }
      isApp: true
      isAbstract: false
      icon: web
      states:
          - key: NEW
            name: { en: "New" }
            icon: fiber_new
            color: '#FFEB3B'
            next:
                - stateKey: ACTIVE
                  name: { en: "Activate" }
          - key: ERROR
            name: { en: "Error" }
            icon: fiber_new
            color: '#FF0000'
            next:
                - stateKey: ACTIVE
                  name: { en: "Activate" }
          - key: ACTIVE
            name: { en: "Active" }
            icon: play_arrow
            color: '#4CAF50'
            next:
                - stateKey: SUSPENDED
                  name: { en: "Suspend" }
          - key: SUSPENDED
            name: { en: "Suspended" }
            icon: stop
            color: '#795548'
            next:
                - stateKey: ACTIVE
                  name: { en: "Activate" }
                - stateKey: DELETED
                  name: { en: "Delete" }
          - key: DELETED
            name: { en: "Deleted" }
            icon: stop
            color: '#1a1333'
      dataSpec: |
                {
                    "type": "object",
                    "title": "Data",
                    "properties": {
                        "uaa": {
                            "title": "Uaa",
                            "type": "object",
                            "properties": {
                                "create" : {
                                    "title": "Create",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "delete" : {
                                    "title": "Delete",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "manage" : {
                                    "title": "Manage",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                }
                            }
                        },
                        "entity": {
                            "title": "Entity",
                            "type": "object",
                            "properties": {
                                "create" : {
                                    "title": "Create",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "delete" : {
                                    "title": "Delete",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "manage" : {
                                    "title": "Manage",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                }
                            }
                        },
                        "gate": {
                            "title": "Gate",
                            "type": "object",
                            "properties": {
                                "create" : {
                                    "title": "Create",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "delete" : {
                                    "title": "Delete",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "manage" : {
                                    "title": "Manage",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                }
                            }
                        },
                        "dashboard": {
                            "title": "Dashboard",
                            "type": "object",
                            "properties": {
                                "create" : {
                                    "title": "Create",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "delete" : {
                                    "title": "Delete",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "manage" : {
                                    "title": "Manage",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                }
                            }
                        },
                        "timeline": {
                            "title": "Timeline",
                            "type": "object",
                            "properties": {
                                "create" : {
                                    "title": "Create",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "delete" : {
                                    "title": "Delete",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "manage" : {
                                    "title": "Manage",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                }
                            }
                        },
                        "balance": {
                            "title": "Balance",
                            "type": "object",
                            "properties": {
                                "create" : {
                                    "title": "Create",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "delete" : {
                                    "title": "Delete",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                },
                                "manage" : {
                                    "title": "Manage",
                                    "type": "object",
                                    "properties": {
                                        "success": {"title": "Success", "type": "boolean"},
                                        "errorMessage": {"title": "Error message", "type": ["string","null"]}
                                    }
                                }
                            }
                        }
                    }
                }
```

## Create new tenant

* Go to the `Tenant` application and add new tenant:
  * `name` - a tenant name should be in lower case with latin letters and numbers only. 
<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-new-tenant-create.png" width="800">

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-new-tenant-created.png" width="800">

* Press button Activate and wait until Tenant will be activated.
<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-new-tenant-activate.png" width="800">

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-new-tenant-activated.png" width="800">

* Add domain name into `/etc/hosts` like:
```
127.0.0.1       <name>.local
```

* On in the browser: `<name>.local`
<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-new-tenant-default-dashboard.png" width="800">

Default user `<name>/P@ssw0rd` could be used to sign-in.