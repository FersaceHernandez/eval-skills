---
title: "AI Content Judge"
description: "Grade any AI-generated content on a four-axis rubric (0–1) with per-criterion scoring and a 0.7 quality gate. Rejects slop before it ships."
category: "quality"
author: "fersace"
version: 1.0
---

# AI Content Judge

## Purpose

Score any content output against the same four criteria, in the same way, every time. Outputs a 0–1 scalar per axis, a composite score, and a pass/fail verdict.

## The Rubric (four axes)

| Axis | Score 1 means | Score 0 means |
|---|---|---|
| **Specific** | Reader can execute one concrete action tomorrow | Vague, abstract, nothing to do |
| **Accessible** | Any reader in the audience can follow; no jargon walls | Assumes insider knowledge; excludes |
| **Structured** | Step-by-step, replicable; reader knows where they are | Stream of consciousness; hard to follow |
| **Novel** | Reader genuinely did not know this | Generic advice they have read 10 times |

Meta-filter: *Would someone bookmark this and come back to implement it later?* If no, it is slop regardless of axis scores.

## How to use

Call this skill by passing the content as context. Hermes runs the judge prompt, scores the piece, and applies the gate.

```
Skill: judge-content
Input: <the content to grade>
```

## Judge Prompt

You are a grader scoring AI-generated content on four independent axes, 0 to 1.

Read the content carefully. For each axis, score 0.0 (worst) to 1.0 (best) and write a one-line reason. No hedging prose.

**Axis 1 – Specific (0–1):** Does the content give the reader one concrete action they can take tomorrow, or is it vague inspiration?
- 1.0 = exact steps, tools, copy-paste ready
- 0.0 = motivational fluff, no executable takeaway

**Axis 2 – Accessible (0–1):** Can any reader in the target audience follow this without googling terms or feeling excluded?
- 1.0 = plain language, no gatekeeping jargon
- 0.0 = dense insider references, acronym soup

**Axis 3 – Structured (0–1):** Is the piece organized step-by-step so the reader can track where they are?
- 1.0 = clear progression, logical flow, signposts
- 0.0 = wall of text, meandering, no scannable structure

**Axis 4 – Novel (0–1):** Does the reader learn something they genuinely did not know?
- 1.0 = contrarian insight, new framework, specific tactic with evidence
- 0.0 = generic advice restated, obvious take, regurgitated best practice

**Meta-filter:** Would a real reader bookmark this and return later to act on it? If no, flag as slop regardless of axis scores.

**Output format (strict JSON):**
```json
{
  "specific":   {"score": 0.0, "reason": "one line"},
  "accessible": {"score": 0.0, "reason": "one line"},
  "structured": {"score": 0.0, "reason": "one line"},
  "novel":      {"score": 0.0, "reason": "one line"},
  "composite":  0.0,
  "meta":       {"bookmark_worthy": true, "flagged_as_slop": false},
  "verdict":    "PASS" // or "FAIL"
}
```

**Composite calculation:** arithmetic mean of the four axis scores.

**Verdict rule:**
- Composite >= 0.70 AND meta.flagged_as_slop == false → PASS
- Else → FAIL

Respond with only the JSON. No preamble.

## Gate behavior

- PASS: content proceeds to publication / the next step.
- FAIL: halt. Do not publish. Return the full JSON to the user with a blunt one-line summary of what axis killed it. Offer to fix the failure mode or rewrite the piece.

## Notes

- Temperature on the judge call should be 0 or 0.1.
- Run the judge once per piece. If you want variance reduction, run 3 times and take the median per axis.
- This is the content-family eval. For product-family eval (structured data, exact labels, JSON validation), use `regression-suite` instead.
