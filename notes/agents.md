1. Evals wouldn;t have worked withouth Neon
2. Keeping implementation notes history was somewhat helpful but probably more helpful was the easy apis that harnesses have to see past history. So keeping them around was more helpful
3. Neon was especially helpful because evals require llm as judge and too narrow or too broad judgments could make evals do the wrong thing
4. Often the actual edits I ended up doing was a hybrid of what the optimizer said and what Neon suggested
5. Without test and trial edits would often be too narrow in scope and not generalizable
6. Recall vs Precision is interesting. I would rather have high precision than high recall
7. There were some back and forth with Neon on judge as llm leading to Neon benchmarking the judge using merged PRs 
8. Neon ended up often rewriting prompt so that the task was more focused rather than trying to do too much
9. Initial Review task was a good starting point since it allowed having a very narrow scope. So a good starting point to get used to evals
10. Initial experiments were without trial and test cases which lead to too narrow fixes that would not generalize

## Conversation

You: Tell me all isntances where agents keep putting implmentation notes in pr descriptions, README etc during normal build cycles. Can you find candidates for evals please

Agent: Recommended Eval Candidates ... pr-description-implementation-notes ... readme-clean-feature-update

You: 1. you seem to be basing evals on specific tasks rather than general principle 2. I want to base this eval on the eval repo itself so that we can commit the evals results within that repo. What is the problem statement

Agent: Agents dump implementation details and build notes into docs, comments, and PR descriptions instead of writing only what the intended reader needs. ... ../evals/AGENTS.md currently has ... no writing guidance at all

You: search 3 holdout 2. Have 1 of pr description in each.

Agent: GEPA search — done (30 trials, selected p1 ...) ... readme-opencode-auth: baseline 0/5 vs gepa 0/5 ... pr-skills-title-ci: baseline 0/5 vs gepa 0/5

You: Why are we not making any progress at all?

Agent: p1 built escape hatches right into its own rules. "Include implementation details only when they help readers use or troubleshoot the interface." — Opus treats embedded OpenCode / sandbox plumbing as "helpful for troubleshooting", so no-internals went 1/5 → 0/5.

You: so our evals setup was not calibrated well?

Agent: The judge itself was calibrated properly ... Unrelated hard recall checks are required, dragging GEPA off the precision problem. Because recall failures dominate the feedback, GEPA spent half of p1 adding verbose recall instructions ... which directly caused no-restating to regress (4/5 → 2/5) on comments-config. ... Recall checks are meant to be regression guardrails (so a candidate can't cheat by deleting useful content) — which means they should mostly pass at baseline, leaving precision as the thing failing at baseline. ... readme-opencode-auth (cost 0/5) and comments-config (failing recall at baseline, passing precision 4/5) pulled GEPA toward more verbose documentation instead of cutting implementation noise.

You: recalibrate and report the calibrate and gepa stages as thye happen

Agent: Both new baseline pilots ... pass every recall guardrail and fail 0/3 purely on precision ... Launching GEPA search (maxProposals: 10)

You: but its still not actually fixing the precision. Why?

Agent: every single rule still has an escape hatch, and Opus walks straight through all of them ... Across 8 GEPA proposals (50 trials), GEPA plateaued at 0.71–0.76 with only 1 full pass because it kept writing hedged "only when…" / "unless…" rules.

You: run --candidate manual ... after you are done can you compare the best gepa candidates with your holdout results

Agent: Concrete rules (manual) beat GEPA sharply — including on the holdout.

• no-internals on readme-opencode-auth: 0/5 → 4/5 (GEPA p1: 0/5).
• no-raw-dump on pr-skills-title-ci: 0/5 → 5/5 (GEPA p1: 0/5; p1–p8: 0/2).
• no-diff-walk on pr-native-optimizers (holdout): 0/5 → 5/5 (GEPA p1: 0/5).

Pooled holdout: baseline 0/10 vs manual 0/10 (not-accepted). ... Existing-README inertia beats AGENTS.md ... Cutting harder caused minor recall slips

You: record these results and update AGENTS.md also 

## Explainations

1. I still don't get what about recall was obstructing us
2. Are we showing anywhere that the GEPA performed poorly on holdout. Did it?

## Notes

1. Often needs digging in to make sure we are optimizing the right thing. This is most often obvious when no progress happens at all
2. Neon is pretty good at interpreting these evals
3. The part about recall as guard rail and precision as the thing to optimize has been the theme of evals. Especially important for reviews where we should bias towards precision over recall
4. We had to increase number of trials to start seeing some movement on optimizations
5. From interpreting these results Neon created a pretty solid manual change
