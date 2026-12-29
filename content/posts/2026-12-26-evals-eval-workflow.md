---
title: "Evals: Eval workflow"
date: 2026-12-26
draft: true
---

<!--
1. Train and test are necessary otherwise fixes are too narrow and don't generalize
2. Workflow
    a. Figure out cases needing optimization by asking Neon to go through opencode sessions
    b. Ask it to create train and test cases
    c. Judge the LLM judge by making sure its judging succesful cases correctly, failed cases correctly etc
    d. Judge the final edit. Is it over-prescriptive, over-defensive (2 traits most common among agents), just too much?
    e. Ask Neon to create a hybdrid with what is a concise but more understandable version 
    f. Hybdrid cases need validation on the same setup to prove its actually worth it
-->

## Heading 1

{{< transcript >}}
{{< turn who="me" >}}
Tell me all instances where agents keep putting implementation notes in PR descriptions, README etc. during normal build cycles. Can you find candidates for evals please?
{{< /turn >}}
{{< turn who="agent" >}}
Recommended Eval Candidates: `pr-description-implementation-notes`, `readme-clean-feature-update`.
{{< /turn >}}
{{< turn who="me" >}}
1. You seem to be basing evals on specific tasks rather than a general principle.
2. I want to base this eval on the eval repo itself so that we can commit the eval results within that repo. What is the problem statement?
{{< /turn >}}
{{< turn who="agent" >}}
Agents dump implementation details and build notes into docs, comments, and PR descriptions instead of writing only what the intended reader needs. `../evals/AGENTS.md` currently has no writing guidance at all.
{{< /turn >}}
{{< /transcript >}}

## Heading 2

{{< transcript >}}
{{< turn who="me" >}}
Search 3, holdout 2. Have 1 of PR description in each.
{{< /turn >}}
{{< turn who="agent" >}}
GEPA search — done (30 trials, selected `p1`).

- `readme-opencode-auth`: baseline 0/5 vs gepa 0/5
- `pr-skills-title-ci`: baseline 0/5 vs gepa 0/5
{{< /turn >}}
{{< turn who="me" >}}
Why are we not making any progress at all?
{{< /turn >}}
{{< turn who="agent" >}}
`p1` built escape hatches right into its own rules. *"Include implementation details only when they help readers use or troubleshoot the interface."* — Opus treats embedded OpenCode / sandbox plumbing as "helpful for troubleshooting", so `no-internals` went 1/5 → 0/5.
{{< /turn >}}
{{< /transcript >}}

## Heading 3

{{< transcript >}}
{{< turn who="me" >}}
So our evals setup was not calibrated well?
{{< /turn >}}
{{< turn who="agent" summary="The judge was calibrated fine — unrelated hard recall checks were dragging GEPA off the precision problem." >}}
The judge itself was calibrated properly. Unrelated hard recall checks are required, dragging GEPA off the precision problem. Because recall failures dominate the feedback, GEPA spent half of `p1` adding verbose recall instructions, which directly caused `no-restating` to regress (4/5 → 2/5) on `comments-config`.

Recall checks are meant to be regression guardrails (so a candidate can't cheat by deleting useful content) — which means they should mostly pass at baseline, leaving precision as the thing failing at baseline. `readme-opencode-auth` (cost 0/5) and `comments-config` (failing recall at baseline, passing precision 4/5) pulled GEPA toward more verbose documentation instead of cutting implementation noise.
{{< /turn >}}
{{< turn who="me" >}}
Recalibrate and report the calibrate and GEPA stages as they happen.
{{< /turn >}}
{{< turn who="agent" >}}
Both new baseline pilots pass every recall guardrail and fail 0/3 purely on precision. Launching GEPA search (`maxProposals: 10`).
{{< /turn >}}
{{< turn who="me" >}}
But it's still not actually fixing the precision. Why?
{{< /turn >}}
{{< turn who="agent" >}}
Every single rule still has an escape hatch, and Opus walks straight through all of them. Across 8 GEPA proposals (50 trials), GEPA plateaued at 0.71–0.76 with only 1 full pass because it kept writing hedged *"only when…"* / *"unless…"* rules.
{{< /turn >}}
{{< /transcript >}}

## Heading 4

{{< transcript >}}
{{< turn who="me" >}}
Run `--candidate manual`. After you are done can you compare the best GEPA candidates with your holdout results?
{{< /turn >}}
{{< turn who="agent" summary="Concrete manual rules beat GEPA sharply on train and holdout, though pooled holdout stayed 0/10." >}}
Concrete rules (manual) beat GEPA sharply — including on the holdout:

- `no-internals` on `readme-opencode-auth`: 0/5 → 4/5 (GEPA `p1`: 0/5)
- `no-raw-dump` on `pr-skills-title-ci`: 0/5 → 5/5 (GEPA `p1`: 0/5; `p1`–`p8`: 0/2)
- `no-diff-walk` on `pr-native-optimizers` (holdout): 0/5 → 5/5 (GEPA `p1`: 0/5)

Pooled holdout: baseline 0/10 vs manual 0/10 (`not-accepted`). Existing-README inertia beats `AGENTS.md`, and cutting harder caused minor recall slips.
{{< /turn >}}
{{< turn who="me" >}}
Record these results and update `AGENTS.md` also.
{{< /turn >}}
{{< /transcript >}}
