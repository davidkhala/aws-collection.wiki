# CloudWatch 
- [statsD support](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-custom-metrics-statsd.html)


# EventBridge
We recommend the use of Java package-name style reverse domain-name strings.
**Minimum information needed for a valid custom event**
When you create custom events they must include the following fields:
- `detail` – A JSON object that contains information about the event. It can be "{}".
- `detail-type` – A string that identifies the type of event.
- `source` – A string that identifies the source of the event. Customer-generated events can have any value here, as long as it doesn't begin with "aws." 

## Limit
- TPS: 100,000
- Latency: 500 ms
- No FIFO: ordering is not guaranteed.
- Up to 300 rules 
- a hard limit of 5 targets per rule.
- No default email or SMS messages target like SNS
