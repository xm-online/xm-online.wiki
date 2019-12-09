Using this feature developer can configure integration with [Telegram bots api](https://core.telegram.org/bots)

## Configuration
Create configuration file in your configuration repository project
```
/config/tenants/<tenant>/communication/communication.yml
```

with the next structure:

```yaml
---
telegram:
  - key: key1 
    token: telergam-bot-token
```

Where:
* key - unique key of telegram bot;
* token - telegram bot token, received from [telegram @BotFather](https://core.telegram.org/bots#3-how-do-i-create-a-bot)

## Receive message from the telegram chat
All the messages that user writes to the chat with bot will be produced to kafka topic with next name:

```
communication_<tenant-key>_telegram_recive
```

Format of the messages that are produced to kafka is described by class [CommunicationMessage](https://github.com/xm-online/xm-commons/blob/LTS_v2.0.x/xm-commons-messaging/src/main/java/com/icthh/xm/commons/messaging/communication/CommunicationMessage.java)

Example of message that was received from telegram:
```json
{
  "content":"text of the message",
  "sender":{
    "id":"telegram chat id"
  }
}
```

Mechanizm of [dynamic kafka consumers](https://github.com/xm-online/xm-online/wiki/Dynamic-kafka-consumers) can be used for consuming messages from this queue.

## Send message to the telegram chat
For sending message to the telegram chat it should be produced to the topic with next name:
```
communication_<tenant-key>_telegram_send
```

Example of message that should be sent to the topic:
```json
{
  "content":"message text",
  "type":"key1",
  "receiver":[
    {
      "appUserId":"11111"
    },
    {
      "appUserId":"2222"
    }
  ]
}
```

Where:
* $.content - message that should be sent to the telegram chat;
* $.type - key of the telegram chat. This is the value of *key* field from communication.yml configuration file;
* $.receiver[*].appUserId - list of telegram chat ids;