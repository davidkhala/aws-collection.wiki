# SQS
- Messages can be stored in SQS for a short duration of time (maximum 14 days)
- Lambda provides [event source mappings](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html) to capture sqs event

- If you delete a queue, you must wait at least 60 seconds before creating a queue with the same name.
    - `AWS.SimpleQueueService.PurgeQueueInProgress: Only one PurgeQueue operation on ${QueueName} is allowed every 60 seconds.`
- `QueueUrl` is not `QueueName`
    - sample `QueueName`: topicA
    - sample `QueueUrl`: https://sqs.ap-southeast-1.amazonaws.com/616879594671/topicA
    - aws provide `sqs.getQueueUrl` to get QueueUrl from QueueName  
- no way to subscribe listener,only polling to receiveMessage is supported [pull] like kafka
- [message lag] If the number of messages in the queue is extremely small, you might not receive any messages in a particular ReceiveMessage response. If this happens, repeat the request.
## SQS FIFO
By default, FIFO queues support up to 300 messages per second (including send, receive and delete)
- You can enable high throughput mode for FIFO, then 3000 messages per second

# SNS
- Latency: 30ms

# Kinesis
Unfortunately, while Kinesis can handle huge amounts of data, it does not auto-scale. Instead, we must explicitly set the throughput by defining the number of shards our stream will consist of, each shard providing a specified capacity.