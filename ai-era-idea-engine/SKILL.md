---
name: ai-era-idea-engine
description: Evaluate, compare, and deepen startup ideas with a YC-inspired workflow. Use when Codex needs to help a founder choose one idea from several, pressure-test founder/problem fit, prepare expert-level customer interviews, assess whether an AI-native product sits on a real frontier bottleneck, push an idea toward outcome ownership or verticalization, raise the ambition of the concept, or extract the deeper company hiding underneath failed interviews, pilots, or pivots.
---

# AI Era Idea Engine

## Overview

Turn a fuzzy pile of startup ideas into one committed direction, a serious customer-learning plan, and a sharper AI-era company thesis. Use this as an operator workflow, not as a verbatim YC transcript.

If the user asks for direct YC attribution or asks for the "actual YC thing," read `references/yc-source-map.md` first. This skill is grounded in verified YC and Paul Graham material, but several prompts are deliberate synthesis.

## Workflow

### 1. Frame the starting point

Collect or reconstruct:

- the current shortlist of ideas,
- the founder's background, obsessions, and access,
- the target customer for each idea,
- what has already been tested,
- whether the user wants a quick decision or a full prompt pack.

If the user already has one committed idea, skip the ranking step and go straight to customer depth.

### 2. Pick one idea

Read `references/prompt-pack.md` and use Prompt 1.

When ranking ideas:

- optimize first for founder curiosity and unfair advantage,
- do not let speculative market size dominate the first cut,
- force a single pick unless the user explicitly wants parallel tracks,
- explain what evidence would change the ranking.

Also list the parked ideas so the user can consciously stop splitting attention.

### 3. Burn the boats

Once an idea is chosen:

- restate it in one sentence: customer, painful problem, promised outcome,
- name what is being paused for now,
- rewrite the story so the founder sounds committed rather than exploratory,
- convert vague interest into a concrete operating hypothesis.

Do not present this as direct YC wording unless the user provides the source. Treat it as a practical commitment step in this synthesized workflow.

### 4. Go deep on the customer

Use Prompt 2 from `references/prompt-pack.md`.

Produce:

- an hour-by-hour or workflow-by-workflow view of the customer's day,
- the major fires and the likely cost of each,
- 15-20 insider interview questions,
- the assumptions that must be validated with real people,
- the signals that would prove the problem is truly hair-on-fire.

State clearly that model-generated customer understanding is preparation, not evidence.

### 5. Run the AI-era filters

Use Prompts 3, 4, and 5 from `references/prompt-pack.md`.

For each filter, return:

- the current thesis,
- the strongest reason it might work,
- the biggest weakness,
- the next real-world test.

Treat the filters as product-shaping tools:

- edge of the models,
- own the outcome,
- most ambitious version.

### 6. Mine the deeper company

After interviews, pilots, or a failed attempt, use Prompt 6.

Identify:

- what repeated across customer conversations,
- what structural bottleneck sat underneath the original request,
- what better company idea is hiding underneath the first one,
- whether the user should refine, verticalize, or pivot.

Preserve the learning trail instead of discarding it.

## Operating Rules

- Be explicit about what is sourced versus inferred.
- Do not attribute unsourced wording to YC, a YC partner, or Paul Graham.
- Prefer one deeply explored idea over several shallow ones.
- Turn model output into fieldwork: interviews, prototypes, pricing tests, and proof of urgency.
- End each pass with the next 3-5 concrete founder actions.
- Keep the model honest about uncertainty, especially around willingness to pay, regulation, and distribution.

## Output Shapes

### Quick Pass

- chosen idea,
- short rationale,
- top risks,
- next 3 actions.

### Full Pack

- chosen idea and parked ideas,
- one-sentence thesis,
- customer deep-dive,
- interview script,
- AI-era filter results,
- ambition ladder,
- deeper-problem postmortem,
- next 3-5 founder moves.

## References

- Read `references/yc-source-map.md` for provenance and source boundaries.
- Read `references/prompt-pack.md` for ready-to-run prompts and output templates.
