---
title: "Learning to work with AI requires speedrunning"
date: 2026-12-29
---

I have been working on setting up [evals](https://github.com/vikramsg/evals) for agent context files.
I decided create a CLI and use agents to write the CLI itself.
While doing this I am learning quite a few lessons

1. Making the CLI self-documenting is way better than over-prescribing via agent instructions
2. Observing how agents use the CLI will indicate what's missing in the CLI (in this case it was clear agents needed a `calibrate` subcommand)

But the more general lesson I am learning is that learning to work with agents requires speedrunning through a lot more changes.
This is especially true because software development is based around incremental changes via diffs.
And diffs are the unit of work for agents also but agents are pathologically afraid of being over-ambitions with the diffs when it comes to refactoring.
They will produce mountains of code that are pure additions, but almost never touch the underlying code.

So a lot of speedrunning initially is required to figure out what rules agents are afraid to violate.
What is wrong with the underlying code, what refactoring is required.
Only once the code has a good core does the speed with which agents add features accelerate.
Otherwise agents will keep writing worse and worse code and keep piling weird bugs.
