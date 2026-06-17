# AI Era Idea Engine Guide

This guide turns a real YC source spine into a workflow you can run today with a free AI model. It is not presented as a verbatim YC handout. Some parts are directly grounded in public YC and Paul Graham material, and some parts are a structured synthesis built from those ideas.

## What I verified

The public source spine is:

- Michael Seibel on problem-first product-market fit and "hair on fire" urgency: [The Real Product Market Fit](https://www.ycombinator.com/blog/the-real-product-market-fit/)
- Blake Scholl on working on something you desperately want to exist and on why bigger ideas can be easier to sustain: [Founder Stories: Blake Scholl of Boom Technology](https://www.ycombinator.com/blog/founder-stories-blake-scholl-of-boom-technology)
- Paul Graham on noticing what's missing and finding the real idea through the process: [How to Get Startup Ideas](https://paulgraham.com/startupideas.html)
- YC's current AI-native thesis: [Requests for Startups](https://www.ycombinator.com/rfs)
- Two concrete full-stack examples: [GovDash](https://www.ycombinator.com/companies/govdash) and [Corgi Insurance](https://www.ycombinator.com/companies/corgi-insurance)

One important caveat: I did not verify a current public YC partner named `John` on YC's People page as of 2026-06-17. The closest public match is `Jon Xu`, but I could not confidently tie the script you pasted to one exact public YC short. Because of that, this guide stays strict about attribution.

## The workflow

1. Pick one idea instead of nurturing five weak maybes.
2. Go deep enough on the customer that your questions stop sounding generic.
3. Test the idea against three AI-era filters:
   - edge of the models,
   - own the outcome,
   - most ambitious version.
4. If the idea breaks, mine the deeper company underneath the failure.

## Before you start

Give the model a short setup block:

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

Why this exists:
YC's public material strongly supports choosing a problem worth obsessive work and not confusing paper reasoning with real product-market fit. The exact `curiosity x unfair advantage` rubric is the synthesis layer.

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

Use the output to prepare for real interviews. Do not mistake the model's day map for evidence.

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

This is the frontier check. It helps you see whether you are riding a capability wave or discovering the missing infrastructure the wave still needs.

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

GovDash and Corgi are the public examples behind this. Both move beyond a narrow tool and closer to owning the actual job.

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

This prompt is there to stop you from accidentally optimizing a small life-consuming idea when a larger one would cost roughly the same amount of your attention and pain.

## Prompt 6: Find The Better Idea Underneath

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

This is where failed ideas become useful. Paul Graham's essay is the source for the broader logic: the wrong first idea often leads to the right deeper one.

## Recommended use

1. Run Prompt 1 once.
2. Commit to one idea.
3. Run Prompt 2 before real interviews.
4. Talk to humans.
5. Run Prompts 3, 4, and 5 after you understand the workflow better.
6. Run Prompt 6 after every major learning cycle.

## Files

The reusable Codex skill lives at:

- `/Users/npatel8/Documents/Master_Folder/IDEa/ai-era-idea-engine`

The provenance notes live at:

- `/Users/npatel8/Documents/Master_Folder/IDEa/ai-era-idea-engine/references/yc-source-map.md`
