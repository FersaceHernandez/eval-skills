---
title: "Regression Suite for AI Output"
description: "Define test cases, metrics, and thresholds to catch regressions before they ship. Runs before deploy, at runtime, or on production samples via cron."
category: "quality"
author: "fersace"
version: 1.0
---

# Regression Suite

## Purpose

Turn quality into a number that blocks bad changes before they reach users. This skill covers both the benchmark definition and the three run modes (regression, runtime gate, production watch).

## The three parts

Every suite has the same three pieces, regardless of task type:

1. **Test cases** – real inputs paired with the correct/expected output (ground truth)
2. **Metrics** – functions that turn an output into a 0–1 score
3. **Threshold** – the line below which nothing ships (default: 0.7)

Skip any of the three and you have a wish, not a gate.

## Test cases

For **structured / product tasks**:
Pull from your real logs. Pick the weird inputs that have broken you before. If a test case is too easy, it is noise.

Format:
```json
{
  "id": "t-001",
  "input": "the actual input",
  "expected_output": "the correct output or validation rules",
  "notes": "what broke here last time"
}
```

For **subjective / content tasks**:
Use your gold standard — your 20–50 best published pieces. Save them in a skill reference or Hermes persistent memory.

## Metrics (pick per task type)

| Family | Metric | When to use |
|---|---|---|
| Classification | Exact match | Single correct label |
| Extraction | Regex validator | Must capture pattern from text |
| Structured data | JSON schema + key-value validator | API response must match shape and values |
| Generative / open-ended | Semantic similarity + judge rubric | No single right answer; grade against ground truth |
| Content | `judge-content` skill rubric | Novelty, structure, accessibility, specificity |

All metrics must return a number in [0, 1]. A number is the only thing you can threshold.

## Threshold

Default: **0.70**

- Composite >= 0.70 for every test case → baseline green
- Any case below 0.70 → regression. Halt. Do not ship.

No exceptions. A 0.69 is FAIL. If you override this, you are reintroducing the ego-driven exception the threshold was built to kill.

## Three run modes

### 1. Regression testing (before deploy)

Trigger: any change to prompt, model, pipeline, or parameters.

Process:
- Run every test case through the new pipeline
- Score each case with the chosen metric
- Compare to baseline scores
- If any score drops, or any new case falls below threshold → notify and block

Use `/goal` in Hermes to lock the agent to running the suite and reporting deltas.

### 2. Runtime gate (guardrail)

Trigger: every live output, or selective sampling.

For **low-latency paths** (chat responses, support tickets):
- Run lightweight validator first (JSON schema, regex)
- If validator passes → ship immediately
- Async judge runs in background; if it flags failure → log and alert, ship is already done

For **high-stakes paths** (financial data, client-facing copy):
- Synchronous judge call, block on FAIL
- Accept latency cost

### 3. Production watch (cron)

Trigger: scheduled cron job sampling real traffic.

Process:
- Sample N recent executions (e.g., 50/day)
- Score with the same metric used in regression
- Track composite score over time
- Alert if line dips below baseline by >0.05

Use Hermes `cronjob` to schedule this. Deliver alerts to Telegram/Slack.

## How to use

### Define the suite

```
Skill: regression-suite
Task: classify support tickets into refund / bug / feature-request
Test cases: 50 real tickets with correct labels
Metric: exact match
Threshold: 0.70
```

### Run regression before a change

```
/goal run regression suite on all test cases, compare to baseline, report delta
```

### Schedule production watch

```
cronjob create --name "ticket-quality-watch" --schedule "0 9 * * *" \
  --prompt "Sample 50 ticket classifications from yesterday, run regression-suite metric exact-match against ground truth, report composite score and any cases below 0.70"
```

## Feedback loop (the arrow that matters)

When a bad output is caught in production:
1. The input + bad output → saved as a new test case
2. Hermes updates the suite skill with the new case
3. Next regression run includes it → the floor rises
4. Repeat → suite hardens automatically

Use Hermes persistent memory or skill file writes to store new cases.

## Notes

- Keep test cases versioned. A changing benchmark hides regressions.
- Product tasks (structured) use validators. Content tasks (subjective) use `judge-content` rubric. Do not mix both into one Frankenstein skill.
- Runtime gates add latency. Use async scoring for everything except high-stakes paths.
- Judge calls have variance (±0.15 on a single 0–1 score). Use `temperature=0`, or majority-vote across 3 runs, for borderline cases.
