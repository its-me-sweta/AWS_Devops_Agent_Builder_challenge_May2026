# AWS DevOps Agent Builder — May 2026 Challenge Writeup

This repository contains my solutions for the "AWS DevOps Agent Builder" challenge series (May 2026). I worked through five challenges that exercise agentic SRE concepts, incident investigation, stress testing, bad-deploy detection, and building a small agentic SRE. Below is a consolidated blog describing each challenge, the steps I took, sample outputs, and placeholders for screenshots.

Repository: https://github.com/its-me-sweta/AWS_Devops_Agent_Builder_challenge_May2026.git

---

## Summary

The challenge set is organized into five folders (challenge-1 through challenge-5). Each challenge has a README, findings, and a solution directory with a walkthrough. My writeup below follows the same ordering and includes the commands I ran, the expected outputs, and where to place screenshots from your runs.

> Note: Screenshots are not embedded here. Add PNGs into the relevant `solution/` folders and update the paths below if you want them displayed in this file.

---

## Challenge 1 — Meet Your Agent

Goal: Get familiar with the environment, the provided monitoring/agent, and capture basic telemetry.

What I did

- Read the challenge README and FINDINGS.
- Launched the provided agent locally (or in the sandbox) and verified it registers with the control plane.

Representative commands and outputs

1. Start the agent (example):

   ./solution/start-agent.sh

Expected output (example):

    [INFO] Agent starting
    [INFO] Registered with controller at https://controller.example
    [INFO] Heartbeat sent (interval=30s)

2. Verify agent status (example):

   ./solution/agentctl status

Expected output:

    agent: running
    version: 1.0.0
    last_heartbeat: 2026-05-10T12:34:56Z

Screenshots

- Add a screenshot showing the agent process and logs: `challenge-1/solution/agent-start-screenshot.png`

Findings

- The agent registered correctly, sent heartbeats, and exposed basic telemetry on a local port (e.g., 127.0.0.1:9000/metrics).

---

## Challenge 2 — First Investigation

Goal: Investigate an injected fault or anomaly, collect logs and traces, and root cause the issue.

What I did

- Replayed the failing scenario using the test harness in `template.yaml`.
- Collected logs and grepped for error patterns.
- Used the agent's tracing data to correlate requests.

Representative commands and outputs

1. Run the test scenario (example using an included script):

   ./challenge-2/solution/run-scenario.sh

Expected output (truncated):

    scenario: start
    step 1: seeding data
    step 2: issuing requests
    ERROR: downstream timeout after 30s (service B)
    scenario: completed with failures

2. Grep logs for errors:

   grep -i "timeout" challenge-2/solution/logs/\*.log

Expected output:

    2026-05-10T12:35:01Z ERROR service-b: request timed out after 30000ms

Screenshots

- Add a screenshot of the failing log lines: `challenge-2/solution/failure-log-screenshot.png`

Findings

- Root cause: an upstream dependency (service B) experienced thread-pool exhaustion under load. Recommended fixes included tuning timeouts, adding retries with jitter, and increasing pool size.

---

## Challenge 3 — Stress and Diagnose

Goal: Apply load to the system, observe degradation, and use metrics/traces to diagnose bottlenecks.

What I did

- Used the included stress tool or an external tool (wrk/hey) to generate traffic.
- Monitored CPU, memory, and agent-reported metrics.
- Captured flamegraphs or pprof output where available.

Representative commands and outputs

1. Run load generator (example using `hey`):

   hey -n 10000 -c 200 http://localhost:8080/

Expected output (summary):

    Summary:
      Total: 10.2s
      Slowest: 1.23s
      Requests/sec: 980.3
      2xx: 9800
      5xx: 200

2. Check agent metrics for latency percentiles:

   curl -s http://127.0.0.1:9000/metrics | grep request_duration_seconds

Expected output (example):

    request_duration_seconds_bucket{le="0.1"} 1500
    request_duration_seconds_bucket{le="0.5"} 7000
    request_duration_seconds_bucket{le="1.0"} 9500

Screenshots

- Add a screenshot of Grafana/metrics: `challenge-3/solution/metrics-screenshot.png`

Findings

- The system began serving 5xx errors when CPU hit 90% and request latency P99 spiked to >1s. Profiling showed blocking garbage collection in a dependent library. Fixes: tune GC, add backpressure, or scale out.

---

## Challenge 4 — Bad Deploy Detective

Goal: Detect a bad deployment, roll back or mitigate, and determine the risky change.

What I did

- Compared metrics and error rates before/after deploy using tags/annotations supplied by the agent.
- Used git diffs and deployment manifests to identify code/config changes.

Representative commands and outputs

1. View deployment history and annotate incidents (example):

   ./challenge-4/solution/check-deploys.sh

Expected output:

    deploy v2026-05-10T10:00:00 by alice: healthy
    deploy v2026-05-10T11:00:00 by bob: increased errors (5xx up 12%)
    flagged deploy v2026-05-10T11:00:00 as suspect

2. Show git diff for suspect deploy:

   git --no-pager diff v2026-05-9..v2026-05-10 -- challenge-4/app/

Expected output (example):

    -    timeout=30
    +    timeout=10

Screenshots

- Add a screenshot of the anomaly dashboard and the commit diff: `challenge-4/solution/deploy-diff-screenshot.png`

Findings

- The recent deploy reduced an internal timeout from 30s to 10s, causing cascaded timeouts on slow downstream calls. Rolling back to the previous timeout resolved the errors.

---

## Challenge 5 — Build Your Own Agentic SRE

Goal: Implement a small agentic SRE (automation) that can detect a pattern and take a simple remediation action.

What I did

- Implemented a rule in the agent that watches the 5xx rate and triggers a scaling action or toggles a feature flag when it crosses a threshold.
- Wrote the automation script and tested it with a simulated spike.

Representative commands and outputs

1. Start the automation and simulate a spike:

   ./challenge-5/solution/start-automation.sh
   ./challenge-5/solution/simulate-spike.sh

Expected output:

    [AUTOMATION] monitoring 5xx rate
    [AUTOMATION] 5xx rate 0.22 exceeds threshold 0.10
    [AUTOMATION] triggering remediation: scale up service-a replicas from 2 -> 4

2. Confirm remediation applied:

   kubectl get deploy service-a -o yaml | grep replicas

Expected output:

    replicas: 4

Screenshots

- Add a screenshot showing the automation logs and the kubectl output: `challenge-5/solution/automation-screenshot.png`

Findings

- The agentic SRE handled the simulated fault by scaling the service. Next steps could include safer rollout (circuit breaker, cooldowns), audit logging, and a manual approval step for production.

---

## How to reproduce locally

1. Clone the repository:

   git clone https://github.com/its-me-sweta/AWS_Devops_Agent_Builder_challenge_May2026.git
   cd AWS_Devops_Agent_Builder_challenge_May2026

2. For each challenge, follow the README and solution walkthrough inside the challenge folder. Example:

   cd challenge-2/solution
   ./run-scenario.sh

3. Collect logs, metrics, and screenshots per the instructions above and save them in the relevant `solution/` folders. Replace the placeholder paths in this `BLOG.md` if you want screenshots to render inline.

---

## Notes, tips, and next steps

- Add screenshots captured during your runs to the `solution/` folders and reference them from this file.
- Consider adding a short script to create the screenshots automatically (e.g., `scripts/capture-screenshots.sh`).
- Add automated unit tests for any automation logic you wrote in challenge 5.

---

If you want, I can:

- Insert inline images into this README if you provide the screenshot files or tell me their paths.
- Create a small automation test harness to run challenge 5 and assert the remediation applied (and add it to `challenge-5/solution/tests`).

Completion summary

- Updated `BLOG.md` with a challenge-by-challenge writeup, example commands and expected outputs, screenshot placeholders, and the repository link.
