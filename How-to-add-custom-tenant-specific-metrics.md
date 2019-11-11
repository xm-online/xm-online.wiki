# How to add custom tenant specific metrics

* Add metrics specification .../config/tenants/{tenant}/entity/metrics.yml

Example:
```
- name: name.of.periodic.metric
  updatePeriodSeconds: 60
- name: some.metric.name
- name: some.other.metric.name
```



Where:
* **name** - unique metric identifier.
* **updatePeriodSeconds** - metric update period 

If updatePeriodSeconds not specified, then metric will be calculated every time, when metrics are request.

If updatePeriodSeconds specified, then metric will be calculated every `updatePeriodSeconds`, and when metrics are request last calculated value will be return.

When you call `/management/metrics` on microservice or `/api/monitoring/services/entity/metrics` on `gate`, you will receive 
```
[
  {
    "instanceId": <...>,
    "metrics": {
      "gauges": {
        ...
        "custom.metrics.compass.appsec.available": {
          "value": null
        },
        "custom.metrics.compass.pfm.available": {
          "value": false
        },
        "custom.metrics.compass.sftp.available": {
          "value": false
        },
        ...
      },
      ...
   },
 },
 ...
]
```
