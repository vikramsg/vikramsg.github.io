---
title: "Evals: staring into the soul of agents"
date: 2026-12-21
tweet: >-
    I ran evals to see why Opus 5.5 makes weird choices while creating PRs.
    And what I realized was that Opus would rather make its own choices than read my design docs.
    Lesson learnt. Not going to judge models purely on vibes from now on.
---

Editing files like `AGENTS.md` or `SKILL.md` always felt weird to me.
Expressing what I want in English and then just hoping that agents followed them was a strange new way of programming.
No `linting` or `validation` process.
And inevitably it would lead to bloat and often overly narrow choices that agents would make.
So I decided to try my hand at evals and figure out if that made this task more determinstic.

Setting up evals deserves a post by itself so I won't go into it in this post.
Instead I will focus mostly about what I learnt about the 2 models I evaled: Opus 5.5 and GPT 6.2 Sol.
Both, usuually on Medium thinking level.
I heavily used `Neon` for creating the eval setup and it did it really well.
I initially focused on evaling how agents did `review` tasks because that was easier to setup, but later on also did some evals on actual `build` tasks.
Models always ran with the same setup and the harness used was always `opencode`.

First, Opus 5.5.
It is the model I have most consistently used since its launch for build tasks.
Before 5.5 I exclusively used GPT models like 5.6 Sol, 6 Astra and later 6.1 Sol.
But after Opus 5.5 launched, I realized its much better at build tasks (based only on vibes).
I sill relied a lot on GPT 6 Astra for architecture but actual builds were almost always Opus 5.5 (Astra models are usually pretty bad at actual build tasks).
However, even with what I felt was a better model, I would always end up doing reviews, finding issues and then having to do 1-2 rounds of fixes.
Even if the build task started with fairly detailed designs. 

I now think the evals show why.
The first thing I learnt was that Opus more or less ignores anything `not` written in `AGENTS.md`.
That is, if `AGENTS.md` has for eg. a line saying `design patterns for Python are present in docs/python-patterns.md`, Opus will flat out ignore that file.
If the rule wasn't directly written in `AGENTS.md`, then it may as well not exist.
Maybe what Anthropic found was that design docs were on average outdated and built in that behaviour into Opus.
But, the fact is I explicitly created docs so that Opus did not keep using bad patterns.
But since it ignored them, it kept making choices that `it` thought were better than my design docs, but they were usually worse.
And surprisingly the evals found that all I needed to do in `AGENTS.md` was to over-prescribe a bit and say `when editing Python, follow docs/python-patterns.md` and suddenly it started reading them!
Very small change but strong trigger.
Which I have often avoided because I do not want to over-prescribe since agents often tangle themselves into too many constraints and start refusing to do stuff.
I want to make another remark on Opus but first let's talk about the other model.

GPT 6.2 Sol was very surprising.
During evals, we (Neon mostly and I found through its reports to me) found that Sol `always` read the docs.
Even when they were not over-prescribed.
And `always` ignored them.
Because almost always, following these patterns would require doing some amount of refactoring.
And Sol `never` wanted to refactor.
Only add new code.
Surprisingly Opus was not so afraid and actually chose to occasionally refactor.
But since it chose `not to` read the design docs, it came up with worse designs (maybe it would come up with worse designs even if it read the docs but it would probably have been a bit better).
And on tasks where I did not pay much attention, the code would get worse very quickly. 

All in all, I came away with quite a few lessons. 
Starting with the fact that I should do more evals.
The vibes based way to edit `AGENTS.md` and `SKILL.md` does not really work if I cannot determin their effectiveness.
Second, having a store of agent transcripts and an easy way to search them is really useful.
Good on `opencode` to make such a nice API to search past sessions.
Third, I am actually impressed that for all practical purpose I could just replace Opus 5.5 with 6.2 Sol and it would work fairly reasonably if the problem is well specified.
Fourth, to specify the problem well. Even as people have moved off having `plan` and `build` modes, I stayed in that workflow even though I did not maintain separate `plan` and `build` config.
I still spend quite a bit of time on planning out the task and then let agents do the build.
And then review after they are finished.
It has worked fairly well for small tasks, but as the tasks becomes bigger, the code becomes worse.
Now I have a much better idea on why.
And finally, I am even more convinced that the only way this is going to get better for larger tasks is to have 0 tech debt (which is a fantasy but is becoming a bottleneck).
Because if agents don't refactor well, then they will follow existing patterns.
And if existing patterns have tech debt, then its only going to multiply. 

P.S. I wrote this long post about evaling Opus and GPT Sol while doing `all` of the evals using `Neon`. 
Why no `Neon` eval you may ask.
Simple. I am too afraid of Google banning me for using any part of their API wrong.
While both Opus and GPT have good support for `opencode` letting me experiment as much as I want, `Neon` is only tied to `antigravity` and I have heard horror stories about using any part of `antigravity` wrong.

