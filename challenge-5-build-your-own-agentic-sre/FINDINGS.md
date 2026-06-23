# Challenge 5 — Findings

## What I built and how I broke it

I created a Lambda function named `challenge5-timeout`. I intentionally added `time.sleep(60)` while the Lambda timeout was configured to 5 seconds. As a result, every invocation failed with a timeout.

## What the agent found

The Lambda function was timing out because its execution time exceeded the configured timeout. The issue was caused by the Lambda configuration rather than the application logic.

## Fix applied

I increased the Lambda timeout from 5 seconds to 70 seconds and tested the function again. The function executed successfully and returned a 200 response.

## Evidence

- ✅ Screenshot 1: Lambda timeout error (`Task timed out after 5.00 seconds`)
- ✅ Screenshot 2: Successful Lambda execution after increasing the timeout
- ⏳ Bonus: DevOps Agent investigation screenshot (if available)
