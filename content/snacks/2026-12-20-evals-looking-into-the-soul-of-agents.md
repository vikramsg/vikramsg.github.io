---
title: "Evals: Looking into the soul of agents"
date: 2026-12-20
draft: true
notes: >-
    1. Opus does not like to read context references so it has to be told
    2. Sol does read references but is too scared to change anything outside of required functionality changes
    3. Opus is not afraid to refactor but thinks its own choices are better than repo conventions. Basically assumes docs are outdated
---

Editing files like `AGENTS.md` or `SKILL.md` always felt weird to me.
I edit it because a particular thing did not work in the current agent session and then what, it fixes every such future occurence?
Or cause new issues?
There was no `linting` or `validation` process.
And inevitably it would lead to bloat and often overly narrow choices that agents would make.
So I tried something new and in doing so found some fascinating insights.
