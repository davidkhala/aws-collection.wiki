# Lambda
## Schedule Lambda
[3 ways to schedule lambda](https://blog.shikisoft.com/3-ways-to-schedule-aws-lambda-and-step-functions-state-machines/)
- CloudWatch Event
- **new** AWS EventBridge
-  AWS CloudFormation with AWS Serverless Application Model (SAM) templates

## Use container image for lambda function
- it only supports Amazon ECR image in your private repositories. Your public repositories or [AWS ECR Public Gallery](https://gallery.ecr.aws/) is not supported.
- lambda is not designed for long running process, including listener. Start an http listener in lambda will always timeout. A workaround [here](https://bitbucket.org/blog/deploy-an-express-js-app-to-aws-lambda-using-the-serverless-framework)

## Step Functions
if you need a chain of sequential or parallel AWS Lambda functions, using AWS Step Functions to orchestrate them 

QuickStart Execution role
- StepFunctionsExecutionRoleWithCloudWatchLogsDeliveryFullAccessPolicy
- StepFunctionsExecutionRoleWithXRayAccessPolicy

## Limit
- [There is no way to run `npm install` in lambda nodejs environment](https://stackoverflow.com/questions/34437900/how-to-load-npm-modules-in-aws-lambda)
- You can package and deploy Lambda functions as container images of up to **10 GB** in size.
- AWS raises these Concurrent and Memory quotas automatically based on your usage.
- [10 GB function memory](https://aws.amazon.com/blogs/aws/new-for-aws-lambda-functions-with-up-to-10-gb-of-memory-and-6-vcpus/)
- [Scaling Mechanism]: (https://docs.aws.amazon.com/lambda/latest/dg/invocation-scaling.html)
- Function timeout: 900 seconds


## Reference
- [serverless-is-dead](https://www.slideshare.net/ChrisMunns/serverless-is-dead-132954772/1)
- 