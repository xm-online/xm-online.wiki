# xm-monitoring-resource GET /api/monitoring/services/{name}/metrics

## Objective

This API could be used for retrieving information about all metrics of each service instance.

## Parameters
* `name` - name of the service, recived from [this API](https://github.com/xm-online/xm-online/wiki/API-xm-monitoring-resource-GET-api-monitoring-services).

## curl example
```
curl -X GET --header 'Accept: application/json' 
--header 'Authorization: Bearer <token>' '/api/monitoring/services/gate/metrics'
```