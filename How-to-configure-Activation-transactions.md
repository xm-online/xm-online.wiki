# How to configure Activation transactions
## Root element and transactions

The Activation transactions configuration file starts with the `---` and then contains `transactions` element:
```yaml
---
transactions:
    - ...
    - ...
```
* `key` - contains a unique transaction type identification. There is a convention for it: 
  * all letters written in capitals (upper case) 
  * with `-` between words. 
* `retryPolicy` - policy to handle error, now only `RETRY` implemented, but in future will be added `ROLLBACK`.
* `retryCount` - max count of retry (-1 by default and mean infinity). Optional.
* `backOff` - retry backOff (5 by default). Optional.
* `group` - folder where tasks scripts located
* `maxBackOff` - max retry backOff (30 by default). Optional.
* `tasks` - list of tasks.
  * `key` - task type key (it should be unique)
  * `next` - list of tasks that will be executed after task success execution. Optional.
  * `retryPolicy` - task's policy to handle an error, now only `RETRY` implemented, but in future will be added `ROLLBACK`. Optional.
  * `retryCount` - task's max count of retry. Optional.
  * `backOff` - task's retry backOff. Optional.
  * `maxBackOff` - task's max retry backOff. Optional.
  * `depends` - if your task should be executed only after some task, you could specify a list of these tasks. Optional.

Example:

<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-bpmn-activation-flow-example.png" width="800">

```yaml
---
transactions:
  - key: TRANSACTION-TYPE-KEY
    retryPolicy: RETRY
    retryCount: -1
    backOff: 5
    maxBackOff: 30
    group: /folder/subfolder/subsubfolder/
    tasks:
      - key: FIRST-PARALLEL-TASK
        next:
          - FIRST-NEXT-TASK
          - SECOND-NEXT-TASK
      - key: SECOND-PARALLEL-TASK
        isSuspendable: true
      - key: FIRST-NEXT-TASK
        retryPolicy: RETRY
        retryCount: 3
        backOff: 15
        maxBackOff: 300
      - key: SECOND-NEXT-TASK
        next:
          - TASK-WITH-DEPENDS
      - key: TASK-WITH-DEPENDS
        depends:
          - SECOND-NEXT-TASK
          - SECOND-PARALLEL-TASK
```

## Tasks logic
Tasks logic based on the LEP scripts and should located at `/config/tenants/<tenantKey>/activation/lep/tasks` folder. Script pattern name: `Task$$<TRANSACTION NAME>$$<TASK NAME>$$around.groovy`

Example:
```
Task$$TRANSACTION_TYPE_KEY$$FIRST_PARALLEL_TASK$$around.groovy
```
 
Each task gets as input params <code><a href="https://github.com/xm-online/tmf-ms-activation/blob/master/src/main/java/com/icthh/xm/tmf/ms/activation/domain/spec/SagaTaskSpec.java">SagaTaskSpec</a> task</code>, <code><a href="https://github.com/xm-online/tmf-ms-activation/blob/master/src/main/java/com/icthh/xm/tmf/ms/activation/domain/SagaEvent.java">SagaEvent</a> sagaEvent</code>, <code><a href="https://github.com/xm-online/tmf-ms-activation/blob/master/src/main/java/com/icthh/xm/tmf/ms/activation/domain/SagaTransaction.java">SagaTransaction</a> sagaTransaction</code> and <code><a href="https://github.com/xm-online/tmf-ms-activation/blob/master/src/main/java/com/icthh/xm/tmf/ms/activation/service/Continuation.java">Continuation</a> continuation</code>. If your task does not need to be suspended you can call `continuation.continueTask()`.
 
Finish task pattern `OnFinish$$<TRANSACTION NAME>$$around.groovy`. But finish a task it's like a notification. And finish task will not retry in error case. If you need retry on the finish, create a task for it and use depends on a block.
