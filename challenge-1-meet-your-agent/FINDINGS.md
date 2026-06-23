# Challenge 1 — Findings

## What I asked the agent

I asked the AWS DevOps Agent these questions:

1. What resources do I have in this account?
2. Is anything unhealthy right now?
3. Give me a health summary of my environment.

## What the agent told me

The AWS DevOps Agent found 2 AWS Amplify apps in the `eu-north-1` region. Both apps are named `safety_women_AI`, and both were deployed successfully on March 23, 2026.

The agent also found 6 IAM roles. These are mostly service-linked roles, such as Support, Trusted Advisor, Resource Explorer, AI DevOps, and DevOps Agent service roles.

For networking, the agent found only the default VPC in `eu-north-1`, with 3 public subnets and the default security group. No custom networking was found.

The agent said there are no S3 buckets, EC2 instances, Lambda functions, RDS databases, ECS clusters, API Gateways, DynamoDB tables, CloudFront distributions, or other common backend resources.

For health status, the agent said everything looks healthy. Both Amplify apps are running successfully, no CloudWatch alarms are firing, and no failed deployments were found.

The agent also noted that there have not been any deployments in about 3 months. It recommended setting up monitoring, verifying GitHub webhooks if recent code was pushed, and checking whether both Amplify apps are still needed.

## Evidence

- Screenshot 1: Agent showing active resources and 2 Amplify apps.

- Screenshot 2: Agent showing IAM roles, default VPC, and empty services.
- Screenshot 3: Agent showing health status as all clear.
- Screenshot 4: Agent showing environment health summary.
- Screenshot 5: Agent showing observations and recommendations.
