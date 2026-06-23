# Challenge 2 — Findings

## Root cause

The Lambda function failed because the code used config["value"], but config was not defined.

## Fix applied

I defined config before returning the value.

## Evidence

Screenshot 1: Agent root-cause finding.
Screenshot 2: Successful Lambda test and alarm recovery.
