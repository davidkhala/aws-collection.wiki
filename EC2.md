## Schedule auto-down 
[Per EC2 instance](https://successengineer.medium.com/how-to-automatically-turn-off-your-ec2-instance-in-2021-b73374e51090) 
  - [powered by CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/UsingAlarmActions.html#AddingStopActions)
  - Limit: `CloudWatch alarms trigger actions only when the alarm state changes and is maintained for a specified number of periods.`
    - So please please wait for alarm change to a desired state before further action.