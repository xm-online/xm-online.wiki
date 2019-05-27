# LEP - send event in Kafka topic

```groovy
import org.apache.kafka.clients.producer.Callback
import org.apache.kafka.clients.producer.KafkaProducer
import org.apache.kafka.clients.producer.ProducerRecord
import org.apache.kafka.clients.producer.RecordMetadata
import org.slf4j.LoggerFactory

...

def config = lepContext.services.tenantConfigService.getConfig()

Properties props = new Properties()
props.put('zookeeper.connect', config.zookeeper ? config.zookeeper : 'zookeeper:2181')
props.put('bootstrap.servers', config.kafka ? config.kafka : 'kafka:9092')
props.put('key.serializer', 'org.apache.kafka.common.serialization.StringSerializer')
props.put('value.serializer', 'org.apache.kafka.common.serialization.StringSerializer')

def producer = new KafkaProducer(props)

def messageSender = { String topic, String message ->
    String key = new Random().nextLong()
    producer.send(
            new ProducerRecord<String, String>(topic, key, message),
            { RecordMetadata metadata, Exception e ->
                log.info("The offset of the record we just sent is: ${metadata.offset()}")
            } as Callback
    )
}

messageSender('MyTopic', message)
producer.close()
```