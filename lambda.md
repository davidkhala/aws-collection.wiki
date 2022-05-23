if you need a chain of sequential or parallel AWS Lambda functions, using AWS Step Functions to orchestrate them 

## Schedule Lambda
[3 ways to schedule lambda](https://blog.shikisoft.com/3-ways-to-schedule-aws-lambda-and-step-functions-state-machines/)
- CloudWatch Event
- **new** AWS EventBridge
-  AWS CloudFormation with AWS Serverless Application Model (SAM) templates

## Use container image for lambda function
- it only supports Amazon ECR image in your private repositories. Your public repositories or [AWS ECR Public Gallery](https://gallery.ecr.aws/) is not supported.
- lambda is not designed for long running process, including listener. Start an http server in lambda will always timeout