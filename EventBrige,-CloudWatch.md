# CloudWatch 
- [statsD support](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-custom-metrics-statsd.html)


# EventBridge
## Minimum information needed for a valid custom event
We recommend the use of Java package-name style reverse domain-name strings.
When you create custom events they must include the following fields:
- `detail` – A JSON object that contains information about the event. It can be "{}".
- `detail-type` – A string that identifies the type of event.
- `source` – A string that identifies the source of the event. Customer-generated events can have any value here, as long as it doesn't begin with "aws." 