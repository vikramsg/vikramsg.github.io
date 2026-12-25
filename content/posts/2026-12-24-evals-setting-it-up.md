---
title: "Evals: Setting it up"
date: 2026-12-24
draft: true
---

I wrote a [post](#citation-here) about how models feel.
In it, I used evals to help me base these feelings more concretely via evals.
But I skipped setting up evals completely.
That was because I had a feeling it deserved its own post.
This post is to fill that gap.

<Some way to represent opencode sdk, ax and srt as cards inside the blogpost with links and icons included>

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

```mermaid
flowchart TB
    A["<b>Ax Optimizer</b><br/>(proposes updates to AGENTS.md, SKILL.md, etc.)"]
    O["<b>OpenCode (inside Sandbox)</b><br/>(runs task with updated files)"]
    J["<b>Blind Judge</b><br/>(grades output against rubric)"]

    A -->|"updated context"| O
    O -->|"agent output"| J
    J -->|"score + reasons"| A
```

