# Prompt Pack

Use these prompts with any capable chat model. Replace bracketed placeholders before sending.

## Setup block

Paste this once before Prompt 1 if the model has no context:

```text
Founder background:
[Who I am, what I've built, what industries I know, what access I have]

Constraints:
[Time, capital, technical depth, geography, regulation, distribution]

Current idea list or committed idea:
[Ideas]

What I've already tested:
[Interviews, prototypes, pilots, revenue, failed attempts]
```

## Prompt 1: Pick One Idea

```text
I have several startup ideas. I want a cold, structured comparison that ends with one choice.

Ideas:
[PASTE IDEAS]

Founder background and unfair advantages:
[PASTE BACKGROUND]

Score each idea on only these axes:
1. Founder curiosity/obsession: how likely I am to keep going deep when it gets hard.
2. Unfair advantage: insight, access, distribution, technical edge, or unique experience I already have.

Do not score market size yet unless it obviously kills the idea.

Output:
- A table with both scores from 1-10
- A short explanation of the trade-offs
- One winner only
- A "parked for now" list
- The single strongest fact that would change the winner
```

## Prompt 2: Go Deep On The Customer

```text
Act like a skeptical owner/operator of this exact business:
[TARGET CUSTOMER]

My current idea:
[COMMITTED IDEA]

Walk me through a brutal, realistic day in this customer's life, hour by hour or workflow by workflow. Name the biggest fires, what each fire costs, what gets ignored, and where money or time leaks out.

Then switch modes and generate 20 questions that a real insider could answer but a tourist could not. Make these questions sharp enough to use in live customer interviews.

Output:
- Day map
- Top 5 fires with likely cost/risk
- 20 interview questions
- 5 assumptions I must validate with real humans
- 3 signs this problem is truly hair-on-fire
```

## Prompt 3: Edge Of The Models

```text
Analyze this idea against current frontier AI capabilities:
[COMMITTED IDEA]

Target workflow:
[WORKFLOW]

Tell me the single biggest thing today's best models still cannot do reliably enough for this workflow to fully work at scale.

Separate:
- core model limitation,
- product/integration limitation,
- data limitation,
- trust/compliance limitation.

Then tell me:
- whether model progress alone is likely to close the gap,
- what eval would prove the gap is closing,
- what company could be built if this bottleneck does not close on its own.
```

## Prompt 4: Own The Outcome

```text
My current idea is:
[COMMITTED IDEA]

My customer's real desired outcome is:
[OUTCOME]

Push this idea down the value chain. Do not stop at "software for X."

Show me four levels:
1. Tool
2. Workflow system
3. Service-as-software or managed outcome
4. Full-stack / regulated / category-owning company

For each level, explain:
- what the customer is actually buying,
- what I would have to own to deliver it,
- what trust, licenses, operations, or compliance would become the moat,
- why this level is harder but more valuable.

End by recommending the best wedge now and the best long-term destination.
```

## Prompt 5: Ambition Ladder

```text
Take this startup idea:
[COMMITTED IDEA]

Rewrite it three times.

Version 1 should be the practical wedge.
Version 2 should be materially more ambitious.
Version 3 should be the most ambitious credible version: taking on a regulated industry, a $10B incumbent, or a genuinely hard technical bottleneck.

For each version, include:
- what changes,
- why it matters more,
- what new moat appears,
- what has to be true for it to work,
- what small starting wedge still leads there.
```

## Prompt 6: Find The Better Idea Underneath

Use this after interviews, pilots, or a failed push.

```text
I tested this idea:
[ORIGINAL IDEA]

Here is what I learned:
[INTERVIEW NOTES / PILOT RESULTS / LOSSES / SURPRISES]

Find the deepest structural problem customers kept circling.

Do not just restate the original complaint. Name the underlying bottleneck in the market, workflow, data flow, regulation, trust layer, or economics.

Then propose:
- the better company hiding underneath the first one,
- why it is more fundamental,
- who feels the pain most intensely,
- what the first narrow wedge would be,
- what evidence from my notes most strongly supports the pivot.
```

## Recommended cadence

1. Run Prompt 1 once.
2. Run Prompt 2 before customer interviews.
3. Run real interviews.
4. Run Prompts 3-5 after you understand the workflow better.
5. Run Prompt 6 after every meaningful learning loop.
