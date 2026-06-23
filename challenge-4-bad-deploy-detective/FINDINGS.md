# Challenge 4 — Findings

## Root cause

The Lambda function code was correct, but its execution IAM role was missing the `dynamodb:GetItem` permission to access the `challenge4-data` DynamoDB table. This caused every invocation to fail with an AccessDeniedException.

## Fix applied

Added an inline IAM policy to the Lambda execution role granting `dynamodb:GetItem` permission on the `challenge4-data` DynamoDB table. After applying the policy, the Lambda function executed successfully.

## Evidence

- [x] Screenshot 1: AWS DevOps Agent root-cause finding
- [x] Screenshot 2: Successful Lambda test and CloudWatch alarm showing OK
