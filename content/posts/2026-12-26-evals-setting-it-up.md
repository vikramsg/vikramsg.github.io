---
title: "Evals: Setting it up"
date: 2026-12-26
tweet: |-
    Follow-up to my last post on evals: This time the setup.
    
    It's a TypeScript CLI + SKILL.md wiring together OpenCode,
    Anthropic SRT sandbox, and Ax (DSPy in TS) with LLM as judge.
    Pretty happy with it since it has already done some useful AGENTS.md fixes.
---

I wrote a [post]({{< ref "2026-12-21-evals-looking-into-the-soul-of-agents" >}}) about how models feel.
These feelings were not just vibes, but based on eval results.
But I skipped my actual evals setup in the post.
That was because it deserved its own post.
Which is what we are going to do here.

I started by formulating a [mathematical statement](https://github.com/vikramsg/dotfiles/blob/main/evals/docs/EVALS_CONTRACT.md) so that I had a good idea about what I was trying to do.
It allowed me to figure out what components were required to setup my evals framework.
At a high level I decided to structure the framework as a `SKILL.md` and a CLI.
This is a combination I have increasingly relied on to create repeatable agent workflows.
The skill gives an overview to the agent on what the main tasks are, and how to use the CLI.
And the CLI itself to define the deterministic components of the task.

## CLI

The CLI is vibed in TypeScript.
That was because I wanted to rely on the `OpenCode` SDK as the agent harness,
since `OpenCode` has been the harness I have used most heavily for the past several months (it has changed since Neon came out and I have had to use Antigravity purely because other harnesses are not allowed with Neon).
The 2 other main components I needed were a sandbox library and an optimizer.
Both choices were decided majorly by having a TypeScript version as well as Github popularity.
`Ax` became the optimizer and Anthropic `SRT` the sandbox. 
All these components were wired into the CLI so that an eval was basically setting up inputs and then driving the CLI to create optimized candidates.

{{< cards >}}
{{< card title="OpenCode SDK" url="https://opencode.ai/docs/sdk/" icon="terminal" >}}
Runs the agent session in-process.
{{< /card >}}
{{< card title="Ax" url="https://github.com/ax-llm/ax" icon="sliders" >}}
TypeScript DSPy for optimizing context.
{{< /card >}}
{{< card title="SRT" url="https://github.com/anthropics/sandbox-runtime" icon="shield" >}}
Anthropic's sandbox runtime (`sandbox-exec` / `bubblewrap`).
{{< /card >}}
{{< /cards >}}

## Sandbox

Going into this, I had the vague sense that I would need a sandbox but until I started thinking about the mathematical formulation I did not know precisely why.
After going about setting one up, my primary reason for needing one turned out to be to allow evals to run on past sessions.
In these sessions, I identified problems in the agent approach and so required back and forth with the agent before finally merging the better version.
And so, one of the targets was to figure out if better context could have driven the agent to get to the final solution without the back and forth.
But if the agent had access to GitHub, or past OpenCode sessions etc then it could possibly cheat and come up with the correct solution.
The sandbox is there to prevent this.
It creates a baseline environment that is the same as when the original session happened, but the context is allowed to be updated.
And it cuts off access to the internet.
Except access to the model API's because we still want the agents to work!

```mermaid
flowchart LR
    subgraph S["What the Sandbox Enforces"]
        direction LR
        N["<b>Network</b><br/>Model API only, via proxy"]
        F["<b>Filesystem</b><br/>Isolated workspace only<br/>(no home dir, real repo, or history)"]
        E["<b>Environment</b><br/>Host env vars stripped"]
        N ~~~ F ~~~ E
    end
```


## OpenCode

As I mentioned already, the harness I used for evals was `opencode`.
I have been using `opencode` for quite a while.
I like that I can use multiple models (like GPT series as well as Claude models).
I like that it has great API's for customization.
And I especially like that because I have used it for so long, I have a lot of sessions captured in its history with easy querying available. 
So I could use past sessions as the starting point and then use more or less the same harness to run with context changes during optimization.
And of course its great that it includes a programmable SDK.


```mermaid
sequenceDiagram
    participant H as Host
    participant O as OpenCode (inside Sandbox)
    participant M as Model API

    H->>O: Launch with isolated workspace (no host env)
    H->>O: Pass model creds (config / token)
    O->>M: Model calls (via proxy)
    M-->>O: Responses
    O-->>H: Agent output
```

## Ax

The optimizer was the biggest learning curve for me.
I have on and off tried to figure out what [DSPY](https://dspy.ai/) was but it always felt obtuse.
Part of it was also that this is not like any optimizer I have ever used.
I am familiar with both gradient based optimizations as well as more heuristic optimization algorithms like Genetic Algorithms (GA)
but DSPY felt very strange.
After all there is no gradient, no mathematical formulation.
Its very heuristics based but even heuristic based algorithms like GA have a mathematical formulation that somewhat makes it more understandable.
DSPY is weird in that its very reasoning based. 
It uses scores and reasoning traces to propose context updates which run in a loop.
The loop is the most familiar part here for me.

DSPY of course is Python based, so I adopted `Ax` which is a TypeScript implementation of DSPY.
While DSPY is more than just an optimizer (its a full agent framework) and so is Ax, I am essentially using it as a library for optimizing context.

```mermaid
flowchart TB
    A["<b>Ax Optimizer</b><br/>(proposes updates to AGENTS.md, SKILL.md, etc.)"]
    O["<b>OpenCode (inside Sandbox)</b><br/>(runs task with updated files)"]
    J["<b>Blind Judge</b><br/>(grades output against rubric)"]

    A -->|"updated context"| O
    O -->|"agent output"| J
    J -->|"score + reasons"| A
```

### LLM as Judge 

The other getting used to part of doing evals is the idea of the LLM as a judge.
Essentially, the optimizer requires a score.
And a `gradient`.
Which in this case is the Judge's reasoning as to why it failed an evaluation.
Based on the combination of score and reasoning, the optimizer in `Ax` which is usually GEPA, proposes updates to the context.
As anyone who has worked with LLMs will attest, they are very finicky.
And of course non-deterministic.
So the eval can fail, but not because the framework is wrong.
But because the Judge was not setup correctly.
So one heuristic that helps in this case is to always evaluate the Judge on the actual tasks that passed.
For eg. if the case being evaluated is when we had to go through 2-3 rounds of back and forth before finalizing the solution,
the Judge should report the final result as successful.
But not the intermediate ones.

## Finally

So there it is.
My evals setup.
I have tried to focus this post on the technical setup.
However I will point out again that the setup was (and is) mostly driven by Neon after I had decided `what` I wanted to do and which libraries to use.
Even then there were a lot of learnings before the setup could get to useful state.
And now it feels in a good enough place for me to drive context updates for any repo I am working on.
Which I think is the most important part. 

## Note

1. To get a direct look at the code, point your agent at https://github.com/vikramsg/dotfiles/tree/main/evals which has the full CLI in its current state. In addition [this folder](https://github.com/vikramsg/dotfiles/tree/main/evals/experiments/runs) also has results from actual evaluations.
2. The entire post was hand written by me. The diagrams came from Neon in Antigravity but after a lot of back and forth.
