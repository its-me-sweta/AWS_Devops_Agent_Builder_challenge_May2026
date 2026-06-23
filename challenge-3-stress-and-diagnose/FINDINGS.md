# Challenge 3 — Findings

## Root cause

The EC2 instance was overloaded because busy-loop processes were consuming CPU.

## Fix applied

I connected using Session Manager and stopped the runaway processes.

## Evidence

Screenshot 1: Agent diagnosis.
Screenshot 2: CloudWatch alarm back to OK.
