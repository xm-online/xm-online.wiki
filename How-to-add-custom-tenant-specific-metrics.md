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

Put you implementation of metric to `/config/tenants/{tenantName}/entity/lep/metrics/Metric$$<metric_name>$$around.groovy`

Examples:
```
/config/tenants/{tenantName}/entity/lep/metrics/Metric$$name$of$periodic$metric$$around.groovy
/config/tenants/{tenantName}/entity/lep/metrics/Metric$$some$metric$name$$around.groovy
/config/tenants/{tenantName}/entity/lep/metrics/Metric$$some$other$metric$name$$around.groovy
```


When you call `/management/metrics` on microservice or `/api/monitoring/services/entity/metrics` on `gate`, you will receive 
```
[
  {
    "instanceId": <...>,
    "metrics": {
      "gauges": {
        ...
        "custom.metrics.tenantname.name.of.periodic.metric": {
          "value": 1
        },
        "custom.metrics.tenantname.some.metric.name": {
          "value": true
        },
        "custom.metrics.tenantname.some.other.metric.name": {
          "value": {"or": "some object"}
        },
        ...
      },
      ...
   },
 },
 ...
]
```


For keep state, calculate of some event etc, use `lepContext.metricsContext.getMetricsContext()`.