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
