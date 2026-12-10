---
title: "My agent workflow"
date: 2026-12-10
---

Recently I have been working on a project that has required a massive amount of changes.
It feels like my workflow has changed a lot while working on it and so I wanted to pause and document some of it.
During the project, I was asked to work on what I believe is a single task that is a massive, massive change 
It touches 4 different domains.
Here's how I went about planning the task

I opened one workspace in Herdr.
In the workspace I had one `opencode` session using `gemini-4-neon` and 1 Notes doc in `neovim` open side by side. 
I started by asking a summary on the task which was already written in a Github ticket
Then I started writing down notes as I read through the summary.
Mainly I was noting questions as well as an initial idea of how to break the problem down.
I also started forming ideas about the architecture.
Once I was happy that I understood the broad strokes of the problem I asked `neon` to start a plan doc.

I started by identifying the domains involved and made a mental note to make sure arch should not bleed between domains. 
They should only share types if necessary.
I mapped out the data flow, again mentally, and started by planning for each domain in the sequence of data as it flowed through these domains.
Then I started asking `neon` to give me a design in each domain with the following prompt. 

```
Tell me

1. models to add, change, remove
2. actions that happen on the models and call stack change if any
3. Naming conventions to stick to and some main names to use 

Be concise but sufficient.
```

`neon` if broadly good at giving me something concise enough to judge and yet detailed enough that the eventual code will mostly be right.
But it still usually has issues.
Some of the most frequent issues I find at this point are 

- too much reliance on `if-else` and `None` handling
- names that are really, really vague
- `context poisoning` that is being influenced too much by random things that came up during the discussion or the ticket or in its research

Most of my push back at this point is usually to use more types, typed unions and pattern matching.
And to stick to domain terminology for naming.
All this while I keep updating my notes and asking questions. 
Once I am happy, with my understanding and the design I ask the agent to update the plan and then I go to the next domain. 
If a subsequent domain trips me up, usually it involves reclarifying/changing previous domain plan which is easy since its all one plan doc. 
I never actually look at the plan doc at any point.
Its just there for the agent to maintain a track and in case I actually need to read it.

Once I am happy with the overall pla, an important last step is figuring out the verification plan.
What are the things, the agent will verify?
What evidence will it show?
What is the source of truth?
I want to make sure at this point that the final PR/PR's don't come without realistic verification.

And that's the complete walkthrough of planning.
In this specific case, I spent around 3-4 hours on just this step.
I let `neon` then act as a superviser and let it supervise `opus` through implementation.
I have a whole `handoff` skill for this, but that's probably a topic for another post.
Usually once implementation starts after all of this planning, there are only small changes I need to ask for after reviewing the code.
But the required changes become bigger and bigger as the scope of the task increases or if some part of this whole plan was not clear in my head to start with.

I also did a mental estimate of how much time this task would have taken pre-AI.
I believe this would have taken 3 people 2 weeks to complete.
And it assumed that I broke down the tickets to start with and reviewed every single PR and one of those 3 was me.
By myself and with this setup, its probably close to 1.5 days.
