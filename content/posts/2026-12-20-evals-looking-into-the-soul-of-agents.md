---
title: "Evals: Looking into the soul of agents"
date: 2026-12-20
draft: true
notes: >-
    1. Opus does not like to read context references so it has to be told explicitly to read them
    2. Sol does read references but is too scared to change anything outside of required functionality changes
    3. Opus is not afraid to refactor but thinks its own choices are better than repo conventions. Basically assumes docs are outdated
    4. My painful realization is that agents work best when the code already is good so in the meantime need an additional process to get the best out of them
    5. Which is to plan and bake in refactors into the plan. And of course cleanup has to be continuously done. Which I anyway was doing but this just proves it is required and not just my vibes
    6. Evals wouldn;t have worked withouth Neon
    7. And yet I wouldn't eval Neon for fear of getting banned
    8. Sandboxing became soemthing I had to think about. Not because I wanted to limit what agents did, but because if agents could simply see past history then they could just do the correct thing
    9. Keeping implementation notes istory was somewhat helpful but probably more helpful was the easy apis that harnesses have to see past history. So keeping them around was more helpful
    10. Neon was especially helpful because evals require llm as judge and too narrow or too broad judgments could make evals do the wrong thing
    11. Often the actual edits I ended up doing was a hybrid of what the optimizer said and what Neon suggested
    12. Without test and trial edits would often be too narrow in scope and not generalizable
    13. Recall vs Precision is interesting. I would rather have high precision than high recall
---

Editing files like `AGENTS.md` or `SKILL.md` always felt weird to me.
I edit it because a particular thing did not work in the current agent session and then what, it fixes every such future occurence?
Or cause new issues?
There was no `linting` or `validation` process.
And inevitably it would lead to bloat and often overly narrow choices that agents would make.
So I tried something new and in doing so found some fascinating insights.
