# EC2
## Schedule auto-down
### Usecase: Per EC2 instance 
[powered by CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/UsingAlarmActions.html#AddingStopActions)
- Limit: `CloudWatch alarms trigger actions only when the alarm state changes and is maintained for a specified number of periods.`
  - So please please wait for alarm change to a desired state before further action.
### Usecase: For multiple EC2
- AWS has released a new feature that integrates CloudWatch alarms with `AWS Systems Manager OpsCenter`. 

## Amazon Machine Images(AMI)
- Most of snapshot requires 8GB volume size
  - What is the possible image to support 1GB size?
## User data
Use case: Scripts or cloud-init can retrieve this data at boot time to automate tasks.

User data is available to the instance via the metadata service at `http://169.254.169.254/latest/user-data`


## Troubleshoot
**Q: `CredentialsError: Missing credentials in config`**
- apply IAM role(such as 'AdministratorAccess') to EC2
- Console -> Service: EC2 -> select an instance -> `Actions` -- `Instance Settings` -- `Attach/Replace IAM Role`
## Known issue
No memory usage in native monitoring: every other third-party solution does this out of the box. Oh, and Azure and GCP respective monitoring agents also do this. AWS just doesn't give a single Fuck about this issue.

# Elastic Block Storage (EBS)
Size range: 1GB - 16TB

