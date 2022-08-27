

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