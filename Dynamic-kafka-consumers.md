# Dynamic kafka consumers
Using this feature, developer can configure custom consumer for kafka, and process messages using [LEP](https://github.com/xm-online/xm-online/wiki/LEP-getting-started) mechanizm

## Configuration

1. Add next dependency to **gradle.build** file of your mickroservice
```
compile "com.icthh.xm.commons:xm-commons-topic:xxx"  
```

Available from version 2.1.1 (2.0.25 if you using LTS_v2.0.x)


2. Create configuration file in your configuration repository
```
/config/tenants/<tenant>/<mickroservice-name>/topic-consumers.yml
```

with next structure:

```yaml
---
topics:
  - key: key1 
    typeKey: incoming-messages
    topicName: kafka-queue
    retriesCount: 2 
    backOffPeriod: 10000
    deadLetterQueue: kafka-queue-dead-queue
    logBody: false 
```

Where:
* key - unique key of topic configuration;
* typeKey - name of the Lep handler that will be used for processing;
* topicName - name of the kafka topic from which message must be consumed
* retriesCount - numbers of retries (optional, infinity by default, -1 also mean infinity)
* backOffPeriod - time in milliseconds between retries (optional, 10000 by default)
* deadLetterQueue - name of the topic, to which message must be sent after number of retries is reached (optional)
* logBody - display incoming message in logs (optional, true by default)

3. Create lep handler, based on typeKey value
Next handler must be created for each topic configuration

```
/config/tenants/<tenant>/<mickroservice-name>/lep/topic/OnMessage$$<type-key>$$tenant.groovy
```

**Please notice: symbol *-* (dash) in type key value will be tranformend in *_* (underscore)**