## Turn 1

**User:**
do you see that for evals cli we created a mathematical statement for what the problem statements is

**Assistant:**
Yes — it's in the evals contract:

- **State & intervention:** Fixture filesystem $S = (B, s)$ where $B$ is everything except the context and $s$ is the context. Baseline runs $s$; each candidate runs $s' = s + \Delta$, holding prompt $P$, harness $X$, and sandbox policy fixed.
- **Trial & loss:** Running $X$ with $P$ produces final filesystem $T$, response $R$ (and optional question), from which outcome $O$ is extracted. A blind judge scores $O$ against desired outcome $D$ via rubric checks; loss $L(O, D)$ is the count of failed required checks, and a trial passes iff $L(O, D) < \delta$ with $\delta = 1$.
- **Acceptance target:** Letting $p(s)$ be the pass probability of a fresh trial under context $s$ (estimated empirically over $N$ trials), $\Delta$ helps when:
  - $p(s') > p(s)$, and
  - $p(s') \ge p_{\text{target}}$.
- **Search:** During optimization, search trials score the fraction of required checks passed so proposals can be selected for reducing $L(O, D)$ before any trial passes, while acceptance is decided only on fresh experiment trials with the frozen $\Delta$.

What would you like to do with it?

---

## Turn 2

**User:**
Now if we look at the web console tool. do you see what it is

**Assistant:**
Yes — it is a customer-facing Next.js 16 App.

Are you thinking about writing a similar formal/mathematical problem statement or contract for the web console (for example around authorization/customer isolation, or something else)?

---

## Turn 3

**User:**
Yes I want to write a formal statement. For db access as well as page access. Can we make a statement first about page access? Is that even useful?

**Assistant:**
### Is a page-access statement even useful?

**Yes — because page access and DB access are two distinct trust boundaries, and DB scoping alone does not prevent page-level exposure.**

Concretely, three things live strictly at the page/route boundary in Next.js App Router:

1. **Delivery modes bypass layouts.** A page can be requested as HTML, as an RSC payload (`?_rsc`), or as an RSC fetch claiming layouts are already mounted (`Next-Router-State-Tree`). In Next.js App Router, layouts and child pages render in parallel on the server, and partial RSC fetches can invoke a child page without running a parent layout's authorization gate — meaning a page that relies on a layout check can leak data on RSC requests or inside redirect bodies.
2. **Non-DB and pre-DB surfaces.** Static, config, and object-storage routes, newly added route files, and queries executed before an auth check rejects are page-layer concerns.
3. **A written spec defines the ideal property tests approximate.** Black-box route-auth testing across principals, routes, and request modes checks part of the surface, while a formal statement makes the target property explicit and separates page-layer exposure from database-layer customer isolation.

---

### Draft formal statement: Page & Route Access

#### 1. Domains

- **Customers:** a finite set of customer organizations $\mathcal{O}$.
- **Principals:** at request time $t$ and state $\Sigma_t$, credential $c$ resolves to a principal
  $$u = \text{resolve}(c, \Sigma_t) \in \{\bot, \text{disabled}\} \cup \mathcal{P}$$
  where $\bot$ is unauthenticated or denied, $\text{disabled}$ is a deactivated account, and
  $$\mathcal{P} = \{\text{admin}(a)\} \cup \{\text{viewer}(a, o)\} \cup \{\text{editor}(a, o)\} \qquad (o \in \mathcal{O}).$$
- **Routes:** let $\mathcal{R}$ be the set of all `page.*` and `route.*` entry points. A concrete request targets $(r, \theta, k)$ where $r \in \mathcal{R}$, $\theta$ binds $r$'s dynamic params, and $k$ is the Next.js request mode:
  $$k \in \mathcal{K} = \{\text{html},\ \text{rsc},\ \text{rsc-mounted-layouts}\}.$$

#### 2. Access Policy

Every route is assigned to an area $\text{area}(r) \in \{\text{public}, \text{admin}, \text{customer}\}$.

Define the authorization predicate $\text{Allow}(u, r, \theta, \Sigma_t)$ and observable data owners $\text{Obs}(u, r, \theta, \Sigma_t)$:

| $\text{area}(r)$ | $\text{Allow}(u, r, \theta, \Sigma_t)$ | Observable data owners $\text{Obs}$ when allowed |
| --- | --- | --- |
| `public` | $\top$ | $\emptyset$ |
| `admin` | $u = \text{admin}(a)$ | $\mathcal{O} \cup \{\text{admins}\}$ |
| `customer` | $u \in \{\text{viewer}(a, o), \text{editor}(a, o)\}$ | $\{o\}$ |

When $\neg\text{Allow}(u, r, \theta, \Sigma_t)$, define $\text{Obs}(u, r, \theta, \Sigma_t) = \emptyset$.

#### 3. Invariants

Let $\text{Serve}(u, r, \theta, k, \Sigma_t)$ denote the full HTTP response (status, headers, and body). For every $u, r, \theta, k, \Sigma_t$:

- **P1 (Total route classification):** $\text{area}$ is total on $\mathcal{R}$ — no page or route handler exists outside the defined areas.
- **P2 (Mode-invariant refusal):** If $\neg\text{Allow}(u, r, \theta, \Sigma_t)$, then for **all** $k \in \mathcal{K}$ (including `rsc-mounted-layouts`), $\text{Serve}(u, r, \theta, k, \Sigma_t)$ produces a refusal outcome (redirect or `404` for pages; `403` or `404` for route handlers) — never `ok`.
- **P3 (Non-interference / zero leakage):** Let $\Sigma, \Sigma'$ be any two database + storage states that agree on authentication/session records and on all domain data owned by $\text{Obs}(u, r, \theta, \Sigma)$. Then for all $k \in \mathcal{K}$:
  $$\text{Serve}(u, r, \theta, k, \Sigma) \equiv \text{Serve}(u, r, \theta, k, \Sigma').$$
  In words: data belonging to any customer or admin outside $\text{Obs}$ cannot influence a single byte of status, headers, or body — whether the request succeeds, redirects, or errors.
- **P4 (Gate before work):** If $\neg\text{Allow}(u, r, \theta, \Sigma_t)$, handling the request performs zero domain database or storage reads.

Want to refine any part of this page-access statement (e.g., whether to include Server Actions here or separately), or move on to the DB-access statement?

---

## Turn 4

**User:**
you have gone too forma too quickly. Plus this is implementaiotn details -  let ℛ be the set of all page.* and route.* entry points

**Assistant:**
Fair point — I jumped straight into formal-methods notation and leaked Next.js/filesystem details (`page.*`, `route.*`, `rsc-mounted-layouts`, HTTP status codes).

In the spirit of the evals contract — plain domain terms, minimal symbols, zero implementation details — here is a much simpler starting point for **page access**:

---

### Page access (domain statement)

A request is an **actor** $a$ asking for a **page** $p$ at time $t$.

- **Actors:** every caller resolves at time $t$ to one of:
  - none (unauthenticated, deactivated, or denied),
  - a user of customer $c$, or
  - a platform admin.
- **Pages:** every page belongs to exactly one area:
  - **public** (sign-in and account setup),
  - **admin** (platform administration), or
  - **customer** (a customer's own workspace).

#### Rule

Let $\text{allowed}(a, p, t)$ mean $a$ may open $p$ at time $t$:

- **public:** always allowed.
- **admin:** allowed iff $a$ is a platform admin.
- **customer:** allowed iff $a$ belongs to customer $c$.

Let $\text{scope}(a, p, t)$ be the data $p$'s response is permitted to reveal:
- if not allowed, or **public**: no customer or admin data ($\emptyset$);
- **customer** (allowed for $c$): only $c$'s data;
- **admin** (allowed): all customers and admins.

#### What must hold

For every actor $a$, every page $p$, and every way of requesting $p$:

1. **No unclassified page:** every page belongs to one of the areas above.
2. **Access:** if $\neg\text{allowed}(a, p, t)$, the request is refused.
3. **No leakage:** the response may reveal only data in $\text{scope}(a, p, t)$ — nothing from any other customer or admin, whether the request is allowed or refused.

---

Does this sit at the right level of abstraction? Once this feels right, we can check if anything is missing (e.g., read-only roles or mutations/actions) and then write the matching statement for **DB access**.

---

## Turn 5

**User:**
seems to be but we are still classufying pages as implementation details. It is `every` surface that is accessible via a browser or an api request where api need not just be http requests. How do we define that

**Assistant:**
You define it by the **trust boundary**, not by the UI or transport.

Instead of "pages" or "HTTP routes," define the surface as **all externally reachable operations** $E$:

> An **entry point** $e \in E$ is any operation the system exposes across its external boundary that an outside caller can invoke to observe output or change state — regardless of client (browser, script, service) or transport (HTML, partial UI fetch, file download, RPC, HTTP, WebSocket, etc.).

That immediately removes every implementation detail (`page.*`, URLs, layouts, HTTP status codes) and makes the boundary complete by definition: if an outside caller can trigger it, it is in $E$.

---

### How to classify $E$ without leaking UI structure

Rather than grouping $E$ by UI areas, classify each $e \in E$ only by its **domain contract**:

1. **Public vs. protected** — does $e$ require a resolved actor, or is it open to anyone (sign-in, account activation, recovery)?
2. **Read vs. write** — does $e$ only observe state, or can it change state?
3. **Target scope** — what domain data does $e$ act on: none ($\emptyset$), one customer $c$, or all customers/admins?

---

### The resulting statement (External Access)

An external interaction at time $t$ is a tuple $(u, e, x)$:
- $u$: the **actor** resolved from the caller's credentials at time $t$ (none, user of $c$, or platform admin),
- $e \in E$: any externally reachable entry point,
- $x$: untrusted caller input.

Let $\text{allowed}(u, e, x, t)$ be whether $u$ holds the domain authority for $e$'s action and target scope at time $t$, and let $\text{scope}(u, e, x, t)$ be the subset of domain data $e$ may observe (empty whenever $e$ is public or not allowed).

For **every** $e \in E$, **every** actor $u$, **every** input $x$, and **every** way of invoking $e$:

1. **Total coverage (default deny):** every $e \in E$ has an explicit domain access rule; any unclassified entry point is refused.
2. **Access:** if $\neg\text{allowed}(u, e, x, t)$, the invocation is refused and causes no domain state change.
3. **Observation bound (no leakage):** the output may depend only on data inside $\text{scope}(u, e, x, t)$ — never on any other customer's or admin's data, whether allowed or refused.
4. **Transport independence:** authorization and observation bounds depend only on $(u, e, x, t)$, never on how the request is framed or delivered.
5. **Untrusted input:** caller input $x$ may *select* a target (e.g. a customer ID), never *grant* authority over it.

---

Notice how cleanly this answers your earlier question ("is a page-access statement even useful?"):
- Once generalized from "pages" to **every externally reachable entry point $E$**, it is genuinely useful — it is the **external-boundary contract** of the whole system.
- And it pairs naturally with the **DB-access contract**, which will govern the **internal data boundary**: every query or write $q \in Q$ crossing from the application into the database.

Does this framing feel right, or would you simplify or adjust anything here before we do DB access?

---

## Turn 6

**User:**
Nope again too formal too quickly. Let's start by definig Actors and Entry point. 

The document starts like that. 

Then a single concise statement about what the formal statement is withouyth being too formal. It should be understandable. 

Then another section that defines it more sufficiently. 

Then an appendix that gives examples of what actors are, what entrp points are.

**Assistant:**
Here is a draft structured the way you asked — plain language, zero implementation details in the core statement, and concrete examples deferred to the appendix.

---

# External Access Contract

## Definitions

- **Actor ($a$):** The identity behind a request, resolved by the system from valid credentials at the moment of the request — never from what the request claims. A caller with no valid credentials, or with a deactivated or denied account, has no granted identity.
- **Entry point ($e$):** Any surface the system exposes across its external boundary that an outside caller can invoke to read data or change state — whether through a browser or an API, over any protocol.

## Statement

> Every entry point $e$ must either be explicitly public (touching no protected data) or require an actor $a$ authorized for $e$ and its target scope at the time of the request. Any unauthorized invocation is refused, changes nothing, and reveals no protected data; any authorized invocation may read or change only data within $a$'s authorized scope.

## Sufficient definition

Let $t$ be the time of a request to entry point $e$ with caller-supplied input $x$, and let $a$ be the actor resolved by the system at time $t$.

1. **Complete classification (default deny):** Every entry point $e$ belongs to an explicit access rule that states whether it is public or protected, whether it reads or writes, and what scope of data it targets (none, one customer $c$, or all customers and administrators). An entry point without a rule is refused.
2. **Public entry points:** Open to any actor $a$, and may neither read nor reveal any customer or administrator data.
3. **Authorized access:** A protected entry point $e$ succeeds only when $a$'s role and active permissions at time $t$ authorize both $e$'s operation (read vs. write) and its target scope:
   - **Admin operations** require a platform administrator.
   - **Customer operations on customer $c$** require an actor authorized for $c$ with the required read or write role.
4. **Refusal means no effect and no leak:** Whenever $a$ is not authorized for $e$, the request is refused, performs no domain state change, and reveals no protected data in its response.
5. **Scope bounds output and effects:** Whenever $a$ is authorized for $e$, the response and any state change may depend on and affect only data inside $a$'s authorized scope — never data belonging to another customer or an unauthorized admin record.
6. **Caller input never grants authority:** Input $x$ (such as a customer ID) may select *what* the caller asks for, but authority comes solely from the system's evaluation of $a$ and current state at time $t$.
7. **Invocation-method independence:** Authorization and scope bounds depend only on $(a, e, x, t)$ — never on *how* $e$ was invoked (direct load, partial fetch, scripted call, or transport).

## Appendix: Examples

### Actors

- An unauthenticated visitor, or a caller with an expired, unverified, or disabled account.
- A read-only **viewer** belonging to a single customer $c$.
- An **editor** belonging to a single customer $c$.
- A **platform administrator**.
- An automated API caller presenting a credential (e.g., an API key or service token).

### Entry points

- A full browser page load (e.g., an admin page, a customer page, or a sign-in page).
- A partial or client-side UI fetch (e.g., a Next.js RSC request, with or without mounted layouts).
- A file or data download endpoint (e.g., a CSV export or file download).
- A UI mutation / RPC (e.g., a Server Action creating or deleting a record).
- Any programmatic API endpoint — HTTP/REST, GraphQL, gRPC, WebSocket, or another protocol exposed across the system boundary.

---

How does this feel? If this hits the right level and structure, we can tighten anything here or write the companion **DB Access Contract** in the same style.

---

## Turn 7

**User:**
this doesn't feel good. Don't give me statements yet. 

[quotes the 7-point "Sufficient definition" section above]

Feel like I am missing a variable and function definition. What is the function. Is function the transport. Is variable actor etc. So something like e(a) belongs to a finite set of enumerations. But that doesn't sound right

**Assistant:**
That's a great instinct — my previous draft was a prose checklist with letters sprinkled in, not an actual model of variables and functions.

Here is why `e(a) ∈ {finite set}` felt *almost* right, and why it didn't quite fit: **there are two different functions here**, and `e(a)` tries to squash both into one.

---

### The two functions

1. **The policy function** (the *rule* — what **should** happen):
   This is the one that maps into a small, clean set. Given who is calling and what they are asking for, it says:
   - is it allowed or denied?
   - which slice of data is in scope?

2. **The system function** $F$ (the *reality* — what **actually** runs):
   When a call hits the system, it doesn't just return `allow` or `deny` — it runs against the real data $D$ and returns a response $R$ (and possibly mutates $D \to D'$).

---

### What the variables are

If we separate the two functions, each variable has one obvious job:

| Symbol | What it is | Role |
| --- | --- | --- |
| $a \in A$ | **Actor** (resolved identity) | Variable — input to both policy and system |
| $e \in E$ | **Entry point** (what is being invoked) | Variable — input to both policy and system *(alternatively, each $e$ is itself a system function)* |
| $m \in M$ | **Transport / mode** (browser load, partial fetch, HTTP API, RPC, …) | Variable — input to the **system** $F$, **not** to the policy |
| $D$ | **Data / state**, partitioned by owner (public, each customer $c$, admin) | Variable — input to the **system** $F$ |

Look at how **transport ($m$)** fits now:
- Transport is **not** the function. It is a **variable** the real system $F(a, e, m, D)$ sees, which the policy **ignores**.
- That's why an RSC bypass or an API quirk is even expressible: you can ask whether changing $m$ changes what $F$ returns.

And look at why **$D$ (the data)** has to be a variable too:
- Without $D$, you can only talk about whether the door was locked (`allow` vs `deny`).
- With $D$ partitioned by owner (like $S = (B, s)$ in the evals contract), you can talk about **which part of $D$ is allowed to affect the output $R$** — which is also the exact bridge to the DB-access contract later.

---

### One design choice to settle before writing anything

There are two clean ways to orient $e$:
- **Option 1:** One system function $F(a, e, m, D) = (R, D')$, where $e \in E$ is a variable.
- **Option 2:** Each entry point $e \in E$ *is* a function $e(a, m, D) = (R, D')$.

Mathematically they're equivalent (currying), just a choice of which reads more naturally to you.

Does this breakdown of **variables** ($a, e, m, D$) and **functions** (policy vs. system) feel closer to what was missing?

---

## Turn 8

**User:**
I don't know policy seems like an implementation detial. I think you are either going too deep or too high level. I thinkg there has to be a way of definitng it as a fn and var, but  F(a, e, m, D) = (R, D') gives me not insight. 

Tell me if its closer to this There is a black box system F. And as an actor a, I try to use many different ways of observing it o(F , a, e). Then the observation I get is one of a finite set of enumerations that satisfy a Policy P(a, r)

**Assistant:**
**Yes — that is much closer, and far more insightful.**

Look at why your framing works where `F(a, e, m, D)` didn't:

1. **$F$ is a black box.** You don't model internal state transitions at the external boundary. That cleanly separates this contract from the DB-access contract.
2. **$o$ is the function.** Each way of probing or observing the system (browser load, partial UI fetch, HTTP call, RPC, …) is an observer $o$ applied to $(F, a, e)$. Quantifying "for every observer $o$" is immediately natural and transport-agnostic.
3. **Finite classification against $P$.** Just like the evals contract turns a messy agent session into a pass/fail check against a target, classifying what $o(F, a, e)$ returns into a finite set and checking it against $P$ makes the statement concrete and testable.

---

### Three small knots to untie in your sketch

Before we write any statement, there are three sharp questions your sketch immediately exposes:

1. **$e$ vs. $r$:** You wrote $o(F, a, e)$ and $P(a, r)$.
   - Are $e$ and $r$ the same thing, or is **$e$ an entry point** and **$r$ the resource/data behind it**?
   - Keeping them distinct is actually quite neat: multiple entry points (a page, a CSV export, an API endpoint) can all expose the same resource $r$ (e.g. customer $c$'s dataset), while the rule $P(a, r)$ only needs to be defined on resources, not repeated per entry point.

2. **What is in the finite enumeration of an observation?**
   - Raw output from $o(F, a, e)$ is arbitrary bytes, so we classify it into a finite set.
   - If that set is only `{allowed, refused}`, it misses a real failure mode: a response that *looks* refused (e.g., a redirect) while still containing another customer's data.
   - So the classification of an observation has to reflect **two** things — both still finite:
     - the **access outcome** (e.g. `granted`, `refused`, `not-found`, `error`), and
     - **whose data is observable** in it (a subset of owners: none, customer $c$, another customer, admin).

3. **Observation only, or actions/writes too?**
   - `o(F, a, e)` literally says *observing* $F$ (reads).
   - Do you want this first statement to cover **observation (reads)** only, or **both reads and writes** (e.g. creating or deleting a record) where the effect on $F$ is also checked?

How do those three land with you?

---

## Turn 9

**User:**
r was the resource. But I felt like I introduced P too quickly. However I don't know how else to enumerate

For now the enumeration is probably, denied, accessed. Maybe something else?

Let's include writes also because that misses actions. We want to cover everything but be complete yet undersandable. However than observation doesn work

**Assistant:**
Those three observations actually lock the whole model together cleanly. Let's look at each one without jumping to a full statement yet:

### 1. Replacing "observation" $o$ to include writes
Since $a$ can both read from $F$ and change $F$, replace observer $o$ with an **interaction** (or **invocation**) $i(F, a, e)$: any way actor $a$ calls entry point $e$ on black-box system $F$ (browser load, partial fetch, action submit, HTTP request, RPC, …).

### 2. The enumeration: why 3 ordered values beat `{denied, accessed}`
`{denied, accessed}` has two snags once you include writes and read-only roles:
- It can't tell a **read** from a **write** (e.g. a read-only viewer is allowed to *read* a resource, never *write* it).
- Calling it `denied` blurs the HTTP answer with the actual effect — a redirect looks "denied" on the surface, yet could still leak data in its body.

Instead, look at a 3-value ordered set describing **what happened to a resource $r$**:
$$\text{none} < \text{read} < \text{write}$$
- **`none`**: $r$ was neither revealed to $a$ nor changed.
- **`read`**: $r$ was revealed to $a$, and not changed.
- **`write`**: $r$ was changed (and possibly revealed).

Notice what this fixes automatically:
- A redirect that leaks customer data in its body has effect **`read`**, not **`none`**.
- An unauthorized write that returns an error *after* mutating state has effect **`write`**, not **`none`**.
- Public entry points need no special case: for every protected resource $r$, their effect is simply **`none`**.

### 3. Replacing an abstract "Policy $P$"
You felt `P` came out of nowhere because we hadn't said what `P` *returns*. Once you have the same 3-value set `none < read < write`, you don't need a mysterious "Policy" at all — just a plain access-level function on $(a, r)$:

- **What actually happened** to resource $r$ when $a$ ran interaction $i$ on entry point $e$:
  $$\text{effect}(i(F, a, e), r) \in \{\text{none}, \text{read}, \text{write}\}$$
- **What actor $a$ is permitted** on resource $r$:
  $$\text{allowed}(a, r) \in \{\text{none}, \text{read}, \text{write}\}$$

Then both sides live in the **exact same 3-element set**, and the entire safety requirement is just:
$$\text{effect}(i(F, a, e), r) \le \text{allowed}(a, r)$$

Check how much that single line covers without extra rules:
- Unauthenticated caller leaks data → `read <= none` fails.
- Customer A's page leaks Customer B's data → for $r = \text{Customer B}$, `read <= none` fails.
- Read-only viewer triggers a write → `write <= read` fails.

---

One question to check before we go any further:
- Does **`none < read < write`** cover every access level you care about here, or is there a case where someone can **write without reading** (which would mean a subset of `{read, write}` instead of a linear order — e.g. write-only audit logs)?
- And how does `effect(i(F, a, e), r) <= allowed(a, r)` feel compared to what you had in mind?

---

## Turn 10

**User:**
I don't really know - Does none < read < write cover every access level you care about here, or is there a case where someone can write without reading (

 effect(i(F, a, e), r) <= allowed(a, r) feels better but what is greater or less than mean here? Should it be a set operation?

**Assistant:**
**Yes — a set operation ($\subseteq$) is much cleaner.**

With `<=`, you had to invent an arbitrary order where `write` implies `read`. That's actually *not* always true — for instance, a user action can write an audit log entry without the user being able to read the audit log.

If you make both sides **subsets** of a finite set of operations — say, $\text{Ops} = \{\text{read}, \text{write}\}$ — you don't need any ordering at all:

- $\text{effect}(i(F, a, e), r) \subseteq \{\text{read}, \text{write}\}$ — which operations interaction $i$ actually performed on resource $r$:
  - $\emptyset$ — neither read nor written
  - $\{\text{read}\}$ — revealed, not changed
  - $\{\text{write}\}$ — changed, not revealed
  - $\{\text{read}, \text{write}\}$ — both revealed and changed
- $\text{allowed}(a, r) \subseteq \{\text{read}, \text{write}\}$ — which operations actor $a$ is permitted on resource $r$.

Then the requirement is just **subset inclusion**:
$$\text{effect}(i(F, a, e), r) \subseteq \text{allowed}(a, r)$$

Every case reads directly off the math with no special cases:
- **No access** ($\text{allowed} = \emptyset$): forces $\text{effect} = \emptyset$ (neither read nor written).
- **Read-only** ($\text{allowed} = \{\text{read}\}$): allows $\emptyset$ or $\{\text{read}\}$, rejects anything containing `write`.
- **Write-only** ($\text{allowed} = \{\text{write}\}$): naturally representable without breaking the model.
- **Extensible:** if DB access later needs finer operations (e.g. `insert` vs `update`/`delete` for append-only tables), the exact same $\subseteq$ formula works — only the finite set of operations changes.

---

Two quick things to check before we try drafting anything:
1. Notice $\text{effect}(i(F, a, e), r) \subseteq \text{allowed}(a, r)$ is purely **safety** (never do more than allowed). A broken system that refuses *everybody* ($\text{effect} = \emptyset$) trivially satisfies it. Do you want to leave liveness ("authorized actors actually can access $e$") out of the core statement, or add a small second clause for it?
2. Does `allowed(a, r)` depend on time $t$ (because permissions can expire or accounts can be disabled), or would you rather keep $t$ folded into "at the time of the interaction" in prose so the formula stays clean?

---

## Turn 11

**User:**
1. let's put liveness in there
2. let's leave t out for later

So let's write the full statement again. Replace section 2 with a section title Detailed Statement

**Assistant:**
# External Access Contract

## Definitions

- **Actor ($a$):** The identity behind a request, determined by the system from valid credentials — never from what the caller claims. A caller with no valid credentials, or with a deactivated or denied account, is an unauthenticated actor.
- **Entry point ($e$):** Any surface the system exposes across its external boundary that an outside caller can invoke to read data or change state — whether through a browser or an API, over any protocol.

## Statement

> Across every entry point and every way of invoking the system, no actor can ever read or change any resource beyond what that actor is permitted (**safety**); and whenever an actor is permitted an entry point's intended operation, the actor can carry it out (**liveness**).

## Detailed Statement

Treat the system as a black box $F$.

- Let $R$ be the set of protected **resources** held by $F$.
- Let $\text{Ops} = \{\text{read}, \text{write}\}$ be the operations that can act on a resource.
- Let $i(F, a, e)$ denote actor $a$ invoking entry point $e$ on $F$ using interaction method $i$.
- Define two functions returning subsets of $\text{Ops}$:
  - $\text{effect}(i(F, a, e), r) \subseteq \{\text{read}, \text{write}\}$ — what the interaction actually did to resource $r$: `read` if $r$ was revealed to $a$, `write` if $r$ was changed, $\emptyset$ if neither.
  - $\text{allowed}(a, r) \subseteq \{\text{read}, \text{write}\}$ — what actor $a$ is permitted to do to resource $r$.
- Each entry point $e$ has an intended operation $\text{op}(e) \subseteq \{\text{read}, \text{write}\}$ on its target resource $r_e$ (with $\text{op}(e) = \emptyset$ for public entry points).

Two properties must hold:

1. **Safety (upper bound):** For **every** actor $a$, **every** entry point $e$, **every** interaction method $i$, and **every** resource $r \in R$:
   $$\text{effect}(i(F, a, e), r) \subseteq \text{allowed}(a, r)$$
   - Quantifying over **every $i$** means no transport, framing, or partial-fetch trick can widen access.
   - Quantifying over **every $r \in R$** means even an authorized call to $e$ for one customer cannot leak or modify another customer's resource.
   - Defining `effect` by what *actually* happened means a "refused" response (e.g., a redirect or error) that still leaks data has $\text{read} \in \text{effect}$, and a rejected write that still mutated state has $\text{write} \in \text{effect}$ — both violate safety.
   - Public entry points need no special rule: for an unauthenticated actor, $\text{allowed}(a, r) = \emptyset$ for every $r \in R$, forcing $\text{effect} = \emptyset$.

2. **Liveness (lower bound):** For **every** actor $a$ and **every** entry point $e$ whose intended operation is permitted ($\text{op}(e) \subseteq \text{allowed}(a, r_e)$), there exists a valid interaction $i$ such that:
   $$\text{op}(e) \subseteq \text{effect}(i(F, a, e), r_e)$$
   - For public entry points ($\text{op}(e) = \emptyset$), a valid interaction succeeds while keeping $\text{effect} = \emptyset$ on every protected resource $r \in R$.

*(Time-dependent permissions are omitted here for now and can be layered in by parameterizing `allowed` on time.)*

## Appendix: Examples

### Actors ($a$)

- An unauthenticated visitor, or a caller whose account is disabled ($\text{allowed} = \emptyset$ on all protected resources).
- A **viewer** of customer $c$ (`read` on $c$'s records; $\emptyset$ on every other customer $c'$).
- An **editor** of customer $c$ (`read`/`write` on $c$'s records and settings).
- A **platform administrator** (`read`/`write` on administrative resources).
- An automated API caller presenting a token.

### Entry points ($e$)

- Browser pages (public, customer, and admin pages).
- File and data export handlers.
- Mutating UI actions / RPCs.
- Programmatic API endpoints over HTTP/REST, GraphQL, gRPC, WebSocket, or any other external protocol.

### Resources ($r$)

- Customer $c$'s domain records and downloadable files.
- Customer $c$'s settings and accounts.
- Platform administration records.
- Audit records (an example where an interaction may have $\{\text{write}\}$ without $\{\text{read}\}$).

### Interaction methods ($i$)

- A direct browser page load (HTML).
- A partial client-side navigation fetch (e.g. an RSC request, with or without mounted layouts).
- A form submission or RPC / Server Action call.
- A direct programmatic call (e.g. `curl`, SDK, WebSocket, or gRPC).

---

## Turn 12

**User:**
so this is again confusing to me - effect(i(F, a, e), r). r is part of F right, but now we are putting it outside

**Assistant:**
Great catch — passing `r` outside `F` and wrapping `i(F, a, e)` inside `effect(...)` was unnecessary plumbing.

If $r$ lives inside $F$, you can drop `effect` and the outer `r` completely: let an interaction $i(F, a, e)$ **directly return the set of `(resource, operation)` pairs that actually happened in $F$**.

For example:
- Unauthenticated caller cleanly refused on an admin page $\implies i(F, a, e) = \emptyset$
- Customer A reads A's records $\implies i(F, a, e) = \{(\text{records}_A, \text{read})\}$
- Customer A reads A's records and leaks B's $\implies i(F, a, e) = \{(\text{records}_A, \text{read}), (\text{records}_B, \text{read})\}$

Now all three objects have the **exact same type** — a set of `(resource, operation)` pairs in $F$, where $\text{operation} \in \{\text{read}, \text{write}\}$:

- $i(F, a, e)$ — what **actually happened** when actor $a$ invoked $e$ on $F$ via method $i$.
- $\text{allowed}(a)$ — what actor $a$ is **permitted** to do in $F$.
- $\text{intent}(e)$ — what entry point $e$ is **meant** to do in $F$.

Then the whole thing collapses to two lines:

1. **Safety:** for every $a, e, i$:
   $$i(F, a, e) \subseteq \text{allowed}(a)$$
2. **Liveness:** for every $a, e$, whenever $\text{intent}(e) \subseteq \text{allowed}(a)$, there exists a valid $i$ such that:
   $$\text{intent}(e) \subseteq i(F, a, e)$$

So for any authorized $(a, e)$ and valid interaction $i$, what happens is simply sandwiched between what $e$ is meant to do and what $a$ is allowed to do:
$$\text{intent}(e) \subseteq i(F, a, e) \subseteq \text{allowed}(a)$$

Does this remove the friction? If so, I'll update the full document with this version.

---

## Turn 13

**User:**
Nope. What is allowed or not allowed is scoped to a resouce no? Maybe its i(F, a, e, r) or maybe r = i(F, a, e) I am confused

**Assistant:**
That confusion is completely fair — we used the letter $r$ for two different things, which tangled them up. Let's untangle it with a table.

### Why `r = i(F, a, e)` is much closer than `i(F, a, e, r)`

When actor $a$ hits entry point $e$ on black-box system $F$, the caller does **not** control which resources $F$ actually touches inside — that's the whole point of a bug (e.g., Customer A asks for their own records and $F$ accidentally returns Customer B's records).

So the resources actually read or modified are the **output** of the call, not an input to it:

$$\text{touched} = i(F, a, e)$$

### How that connects to "allowed is scoped to a resource"

Think of permissions as a plain table — rows are **actors**, columns are **resources** inside $F$:

| Actor $a$ | `records(A)` | `settings(A)` | `records(B)` | `admin_data` |
| --- | --- | --- | --- | --- |
| anonymous | — | — | — | — |
| `viewer(A)` | read | — | — | — |
| `editor(A)` | read, write | read, write | — | — |
| `admin` | — | — | — | read, write |

You are right that permissions are scoped to a resource — that's each **cell** of the table:
- **One cell** is `allowed(a, resource)` — e.g. `allowed(viewer(A), records(A)) = {read}`.
- **One whole row** is just all the non-empty cells for actor $a$ collected together — e.g. for `editor(A)`:
  `{ (records(A), read), (records(A), write), (settings(A), read), (settings(A), write) }`.

Now look at `touched = i(F, a, e)`:
- Running `i(F, a, e)` touches some set of `(resource, op)` cells in that table.
- Checking `touched ⊆ row(a)` just says: **every `(resource, op)` that $F$ actually read or modified must be permitted in actor $a$'s row.**

So you don't lose resource-scoping at all — you just check **every** resource $F$ touched against $a$'s row in one shot, instead of having to ask about one resource at a time.

Does the table picture clear up the confusion between `r = i(F, a, e)` and `i(F, a, e, r)`?

---

## Turn 14

**User:**
yes do the statement again and include this example as a serpatae section in the appendix

**Assistant:**
# External Access Contract

## Definitions

- **Actor ($a$):** The identity behind a request, determined by the system from valid credentials — never from what the caller claims. A caller with no valid credentials, or with a deactivated or denied account, is an unauthenticated actor.
- **Entry point ($e$):** Any surface the system exposes across its external boundary that an outside caller can invoke to read data or change state — whether through a browser or an API, over any protocol.

## Statement

> Across every entry point and every way of invoking the system, no actor can ever read or change any resource beyond what that actor is permitted (**safety**); and whenever an actor is permitted an entry point's intended operation, the actor can carry it out (**liveness**).

## Detailed Statement

Treat the system as a black box $F$ holding a set of protected **resources** $R$, and let $\text{Ops} = \{\text{read}, \text{write}\}$ be the operations that can act on a resource.

An interaction with $F$ is evaluated in terms of pairs $(r, \text{op}) \in R \times \text{Ops}$:

- $i(F, a, e) \subseteq R \times \text{Ops}$ — the set of `(resource, op)` pairs that **actually occurred** when actor $a$ invoked entry point $e$ on $F$ using interaction method $i$:
  - $(r, \text{read}) \in i(F, a, e)$ if data from $r$ was revealed to $a$,
  - $(r, \text{write}) \in i(F, a, e)$ if $r$ was modified in $F$,
  - $i(F, a, e) = \emptyset$ if no protected resource was revealed or modified.
- $\text{allowed}(a) \subseteq R \times \text{Ops}$ — the set of `(resource, op)` pairs actor $a$ is **permitted** to perform (equivalently, actor $a$'s row in the actor $\times$ resource permission table).
- $\text{intent}(e) \subseteq R \times \text{Ops}$ — the set of `(resource, op)` pairs entry point $e$ is **meant** to perform (with $\text{intent}(e) = \emptyset$ for public entry points).

Two properties must hold:

1. **Safety (upper bound):** For **every** actor $a$, **every** entry point $e$, and **every** interaction method $i$:
   $$i(F, a, e) \subseteq \text{allowed}(a)$$
   - Quantifying over **every $i$** means no transport, framing, or partial-fetch method can widen access.
   - Because $i(F, a, e)$ records **every** resource $F$ actually touched, an authorized call for one customer that leaks or alters another customer's resource violates safety immediately.
   - Because $i(F, a, e)$ records what **actually** happened rather than the surface status, a refused response (such as a redirect or error) that still leaks data contains $(r, \text{read})$, and a rejected write that still mutated state contains $(r, \text{write})$ — both violate safety.
   - Public entry points need no special rule: an unauthenticated actor has $\text{allowed}(a) = \emptyset$, which forces $i(F, a, e) = \emptyset$.

2. **Liveness (lower bound):** For **every** actor $a$ and **every** entry point $e$, whenever $a$ is permitted $e$'s intended operation ($\text{intent}(e) \subseteq \text{allowed}(a)$), there exists a valid interaction $i$ such that:
   $$\text{intent}(e) \subseteq i(F, a, e)$$
   - Together with safety, every valid authorized interaction is sandwiched between intent and permission:
     $$\text{intent}(e) \subseteq i(F, a, e) \subseteq \text{allowed}(a)$$
   - For public entry points ($\text{intent}(e) = \emptyset$), a valid interaction succeeds while keeping $i(F, a, e) = \emptyset$.

*(Time-dependent permissions are left out here and can be layered in later.)*

## Appendix: Examples

### Actors ($a$)

- An unauthenticated visitor, or a caller whose account is disabled.
- A read-only **viewer** of customer $c$.
- An **editor** of customer $c$.
- A **platform administrator**.
- An automated API caller presenting a token.

### Entry points ($e$)

- Browser pages (public, customer, and administration pages).
- File and data export endpoints.
- Mutating UI actions / RPCs.
- Programmatic API endpoints over HTTP/REST, GraphQL, gRPC, WebSocket, or any other external protocol.

### Resources ($r$)

- Customer $c$'s domain records and downloadable files.
- Customer $c$'s settings and accounts.
- Platform administration records.
- Audit records (where an interaction may perform `write` without `read`).

### Interaction methods ($i$)

- A direct browser page load (HTML).
- A partial client-side navigation fetch (e.g., an RSC request, with or without mounted layouts).
- A form submission or RPC / Server Action call.
- A direct programmatic call (e.g., `curl`, SDK, WebSocket, or gRPC).

### Worked Example: Permission Table and Interactions

Permissions can be read as a table where rows are actors $a$, columns are resources $r \in R$, and each cell lists the operations permitted from $\{\text{read}, \text{write}\}$:

| Actor $a$ | `records(A)` | `settings(A)` | `records(B)` | `admin_data` |
| --- | --- | --- | --- | --- |
| `anonymous` | — | — | — | — |
| `viewer(A)` | read | — | — | — |
| `editor(A)` | read, write | read, write | — | — |
| `admin` | — | — | — | read, write |

Collecting every non-empty cell in an actor's row gives $\text{allowed}(a)$:
- $\text{allowed}(\text{anonymous}) = \emptyset$
- $\text{allowed}(\text{viewer}(A)) = \{(\text{records}(A), \text{read})\}$
- $\text{allowed}(\text{editor}(A)) = \{(\text{records}(A), \text{read}),\ (\text{records}(A), \text{write}),\ (\text{settings}(A), \text{read}),\ (\text{settings}(A), \text{write})\}$

Examples of how concrete interactions check against safety ($i(F, a, e) \subseteq \text{allowed}(a)$) and liveness ($\text{intent}(e) \subseteq i(F, a, e)$):

- **Anonymous caller hits an admin page via RSC and leaks admin data:**
  $i(F, \text{anonymous}, e_{\text{admin}}) = \{(\text{admin\_data}, \text{read})\} \not\subseteq \emptyset$ → **fails safety**.
- **Anonymous caller hits an admin page and is cleanly redirected with no leaked data:**
  $i(F, \text{anonymous}, e_{\text{admin}}) = \emptyset \subseteq \emptyset$ → **passes safety**.
- **`viewer(A)` opens the records view ($\text{intent} = \{(\text{records}(A), \text{read})\}$) and sees only Customer A's records:**
  $\{(\text{records}(A), \text{read})\} \subseteq i(F, \text{viewer}(A), e_{\text{records}}) \subseteq \text{allowed}(\text{viewer}(A))$ → **passes safety and liveness**.
- **`viewer(A)` opens the records view and a query bug also includes Customer B's rows:**
  $i(F, \text{viewer}(A), e_{\text{records}}) = \{(\text{records}(A), \text{read}),\ (\text{records}(B), \text{read})\} \not\subseteq \text{allowed}(\text{viewer}(A))$ → **fails safety**.
- **`viewer(A)` invokes a write action on `records(A)` and the mutation goes through:**
  $i(F, \text{viewer}(A), e_{\text{delete}}) = \{(\text{records}(A), \text{write})\} \not\subseteq \text{allowed}(\text{viewer}(A))$ → **fails safety**.
- **`viewer(A)` opens the records view and the server crashes returning no data:**
  $i(F, \text{viewer}(A), e_{\text{records}}) = \emptyset \subseteq \text{allowed}(\text{viewer}(A))$ (passes safety), but $\{(\text{records}(A), \text{read})\} \not\subseteq \emptyset$ → **fails liveness**.

---

## Turn 15

**User:**
1. create docs/authorization/contract.md and add this to the doc
2. After editing it come back and tell me how usually things like this are turned into actionable verification in industry

**Assistant:**
Created `docs/authorization/contract.md`.

### How industry turns contracts like this into actionable verification

You almost never prove `intent(e) ⊆ i(F, a, e) ⊆ allowed(a)` for a full web stack with a single tool. Instead, teams enforce it with **five complementary layers**, each closing a different quantifier (`∀e`, `∀a`, `∀i`, `∀r`):

#### Layer 1: Single executable definition of `allowed(a)` (Policy-as-Code + policy verification)
- **Industry pattern:** Express `allowed(a)` once in a declarative engine — e.g. **AWS Cedar**, **OPA (Rego)**, or **Zanzibar / OpenFGA / SpiceDB** — instead of scattering `if (role === ...)` checks across handlers.
- **Verification:** Run static/SMT verification directly on the policy itself (e.g., AWS IAM Access Analyzer / Cedar's analyzer) to prove invariants over `allowed(a)` before any app code runs ("no customer actor ever has access to another customer's resources", "no read-only role ever grants `write`").
- **Limit:** Proves the *policy* is sound, not that the application actually calls it.

#### Layer 2: Safe-by-construction types & static analysis (enforcing `∀e` and `allowed(a)` at compile time)
- **Industry pattern:** **Capability tokens** ("parse, don't validate" — e.g. Stripe, Meta's Privacy-Aware Infrastructure, Google's safe frameworks) paired with **AST lint rules** (Semgrep, custom linter rules).
- **Verification:**
  - Every data-access function requires a typed proof of `allowed(a)` that can only be minted by the auth boundary.
  - A static rule checks every entry point (`page.tsx`, `route.ts`, `"use server"` actions, API handlers) so an entry point without an explicit auth gate fails CI before code even runs.
- **Limit:** Catches missing gates and raw-ID bugs, but can still miss framework/transport quirks (how a framework executes layouts, middleware, caching, or serialization).

#### Layer 3: Exhaustive black-box matrix testing (testing `∀a × ∀e × ∀i`)
- **Industry pattern:** **Automated AuthZ matrix suites** + **canary non-interference tests** + **API fuzzers** (e.g. Schemathesis / custom CI harnesses) run against a real built server with a seeded multi-customer fixture (`Customer A` and `Customer B` with unique canary strings).
- **Verification:**
  - **Entry-point discovery (`∀e`):** Automatically enumerate every exposed entry point (routes, Server Actions, OpenAPI operations) and fail CI if any is unclassified.
  - **Read safety:** Call every `(a, e, i)` and assert zero canaries outside `allowed(a)` appear anywhere in status, headers, or body (including redirects and errors).
  - **Write safety:** Snapshot/checksum DB tables (or track writes) before and after every unauthorized call, and assert **zero mutations** on resources outside `allowed(a)` — including cross-customer writes where an actor for Customer A passes Customer B's ID.
  - **Liveness:** Run positive controls verifying authorized `(a, e)` pairs return their expected canaries or perform their expected mutations.

#### Layer 4: Resource-boundary enforcement (DB & storage defense-in-depth)
- **Industry pattern:** **PostgreSQL Row-Level Security (RLS)**, **per-transaction customer scoping**, **least-privilege DB roles**, and **separate read-only vs. read-write DB connections/credentials**.
- **Verification:** Integration tests run under the restricted production SQL role and assert the DB itself refuses out-of-scope reads or writes even if an application handler is buggy.
- **Why this matters:** Even if Layer 2 or 3 has a gap, the database boundary still holds. This is the exact bridge to a companion **DB Access Contract**.

#### Layer 5: Runtime detection & synthetic probing (catching config/environment drift)
- **Industry pattern:** Production **auth-denial alerting**, **audit-log completeness checks**, **scheduled black-box canary probes** against staging/prod (verifying anonymous/low-privilege requests stay denied across deployments), and periodic **red-teaming / pentests**.
- **Why this matters:** Catches things CI cannot see — IAM grants, auth-provider settings, reverse-proxy/CDN caching, or rollout misconfigurations.

---

### Practical takeaway
If you treat `docs/authorization/contract.md` as the **top-level specification**, every verification mechanism maps cleanly to a concrete question:
- *Does every entry point `e` get discovered?* → Discovery check (Layer 2 & 3)
- *Does every interaction method `i` get exercised?* → Multi-mode black-box sweep for reads **and** writes (Layer 3)
- *Can an app bug bypass the check?* → Capability types + DB-boundary enforcement (Layers 2 & 4)
- *Can prod config drift break it?* → Synthetic probes + alerts (Layer 5)

---

## Turn 16

**User:**
so how does one enumerate every entry point. I understand your points about policy but that's a lot more usually about what db access. Right now I am gtalking more about page access, rsc access etc. We would have to either enumerate it deterministically or constrain to a finite enumeratio no?

**Assistant:**
Yes — that's the exact right question, and the answer splits cleanly into **two halves**: enumerating **entry points (`E`)** vs. enumerating **interaction methods (`I`)** (HTML, RSC, mounted-layouts RSC, Server Actions, etc.).

---

### 1. Enumerating entry points (`E`): **yes, you can do this deterministically**

There are two standard ways in industry:

#### A. Read the compiler/runtime's own dispatch manifest (deterministic enumeration)
Instead of scanning source files (`page.tsx` / `route.ts`), read the **compiled manifests the framework itself uses to route requests**. That way you cannot miss something the compiler secretly exposed (like an inline `"use server"` action, a `next.config` rewrite, or a prerendered route).

In Next.js, those exact files already exist right after `next build` under `.next/`:
- `.next/app-path-routes-manifest.json` — every compiled App Router page and route handler.
- `.next/server/server-reference-manifest.json` — every compiled **Server Action**, including its exact `Next-Action` hash ID.
- `.next/routes-manifest.json` — every static/dynamic route, redirect, and rewrite.
- `.next/server/pages-manifest.json` & `.next/prerender-manifest.json` — catches accidental legacy `pages/` routes or protected pages accidentally statically cached at build time.

*(Outside Next.js, the same pattern reads FastAPI's `app.routes`, OpenAPI specs, GraphQL schema `Query`/`Mutation` fields, or gRPC protobuf `FileDescriptorSet`s.)*

The CI rule is simple: **every entry in the build manifests must be classified in the access test matrix; any unknown entry fails the build.**

#### B. Constrain `E` by construction (finite allowlist / single wrapper)
Rather than discovering entry points after the fact, some teams **constrain** what can become an entry point:
- **Gateway/proxy allowlist:** an edge proxy (Envoy, API gateway) rejects any path/method not explicitly listed.
- **Mandatory constructor + lint ban:** every route/action must be exported through a wrapper like `definePublicRoute(...)` or `defineProtectedRoute(...)`, and a lint rule forbids raw default exports or raw `"use server"` functions.

---

### 2. Enumerating interaction methods (`I`): **you can only constrain + curate a finite list**

This is the subtler half — and why RSC bugs happen.

You **cannot** deterministically discover every `i ∈ I` from your own codebase, because `I` is defined by **HTTP and the framework's internal router** (Next.js App Router). A new Next.js version can invent a new header or prefetch mode tomorrow.

So industry handles `I` with **two moves together**:

1. **Maintain an explicit finite list of known framework invocation modes** and multiply it across every discovered `e ∈ E`:
   For Next.js App Router, the known server-dispatch modes are a small finite set:
   - `GET` HTML (full page)
   - `GET` RSC (`RSC: 1`, `?_rsc`)
   - `GET` RSC with mounted layouts (`Next-Router-State-Tree` — skips layouts, runs leaf page directly)
   - `GET` RSC prefetch (`Next-Router-Prefetch: 1`)
   - `POST` Server Action (`Next-Action: <id>` from `server-reference-manifest.json`)
   - `HEAD` / unexpected HTTP methods on route handlers

   Whenever a new framework mode or bypass is discovered, you add **one** mode to `I` and it automatically tests every `e ∈ E`.

2. **Shrink `I` at the edge / framework boundary** (constrain what's allowed to reach the app):
   - Ban features you don't need (e.g., disallow inline `"use server"` closures, restrict allowed HTTP methods).
   - Strip framework-internal headers at the reverse proxy (e.g., `x-middleware-subrequest`).

---

### Why this connects directly back to the DB-access contract

- **`E` is deterministically enumerable** from the build manifests (`app-path-routes-manifest.json`, `server-reference-manifest.json`, `routes-manifest.json`).
- **`I` is only finite-enumerated to the best of our knowledge of the framework** (Next.js + HTTP).

Because an unknown `i` could always exist in a framework upgrade, industry never relies *only* on testing `E × I`: it backs it up by making every data read/write require a verified actor/capability at the **data/DB layer** — so even an unanticipated `i` that reaches a page or handler still hits a wall before touching any resource.

---

## Turn 17

**User:**
but does this include client side interactions. For eg. a REACT button? - [quoting the `.next/` manifest section]

**Assistant:**
**Yes for everything that talks to your Next.js server — with one important exception.**

A React button in the browser can only ever do one of three things when clicked:

### 1. Local browser state only (open modal, sort table, copy text)
- Nothing crosses the network to the server `F`.
- It can only display data that was **already sent** in an earlier page/RSC/API response — so if earlier responses obeyed safety, a local-only button cannot expose or change any new resource.
- *(The only build-time check needed here is that no protected data or secrets were baked into static client bundles under `.next/static/`.)*

### 2. Calls your Next.js server (`onClick`, `<form action>`, `fetch`, `<Link>`, `router.push`)
- **100% covered by the `.next/` manifests.**
- Every Server Action a React button can invoke is compiled into `.next/server/server-reference-manifest.json`; every page or route handler it can navigate to or `fetch` is in `.next/app-path-routes-manifest.json` / `.next/routes-manifest.json`.
- Testing those manifests directly is actually **stronger** than clicking React buttons: a button is never a security boundary. Even if a "Delete" button is hidden or disabled in React for a read-only role, an attacker can still send the `POST` with `Next-Action: <id>` directly. Enumerating `server-reference-manifest.json` catches that even when no button renders.

### 3. Calls another service directly from the browser (the exception!)
- **Not in `.next/` manifests.**
- If browser code calls an external auth provider or third-party backend directly from the browser using public browser configuration (`NEXT_PUBLIC_*`), those calls bypass Next.js completely.
- Those external endpoints are **also** external entry points `e ∈ E` of the overall system, and must be constrained and verified at *that* service's own boundary.

---

### Summary
- **For safety:** you don't need to enumerate React buttons — you enumerate **every server boundary the browser can talk to** (Next.js `.next/` manifests **plus** any direct-from-browser backend).
- **For liveness:** React buttons *do* matter — verifying that an authorized user can actually click through the UI without broken wiring is what browser E2E tests (e.g. Playwright) check.

---

## Turn 18

**User:**
ok let's create a surface-enforcement.md in the same forlder. Let's create a README.md alos to refer to the docs we create in the folder. 

What should this contain, one the next manifest and 2 the interactions with the caveat that this cjhanges per version?

**Assistant:**
Created both files:

- `docs/authorization/README.md` — Index linking the docs in `docs/authorization/`.
- `docs/authorization/surface-enforcement.md` — Surface-verification guide covering:
  1. **Enumerating entry points (`E`) from `.next/` build manifests** — with the caveat that `.next/` manifest filenames and schemas are internal compiler artifacts coupled to the Next.js version and must be re-verified on upgrades with a non-empty baseline assertion so silent schema changes fail loudly.
  2. **Enumerating interaction methods (`I`)** (`GET` HTML, `GET` RSC, `GET` RSC with `Next-Router-State-Tree`, `GET` RSC prefetch, `POST` Server Action `Next-Action: <id>`, and alternative HTTP verbs) — with the caveat that `I` changes across Next.js / RSC versions and must be re-audited on framework upgrades.
  3. **Surfaces outside `.next/` manifests** — static client bundles (`.next/static/`) and direct-from-browser backends.
  4. **Verification criteria and limits** — read safety (canary non-leakage), write safety (zero state mutation), liveness (positive controls + browser E2E), and why data-layer enforcement is still required alongside surface verification.

---

## Turn 19

**User:**
document sounds like implementation notes. Please put references to the app in a dedicated app doc in same folder. Make this doc genercailly about enumerations and interactions in Next js. Create a glossary in same fodler so that docs refer to glossary not each other.

**Assistant:**
Updated `docs/authorization/` so each doc stands on its own and links only to the glossary rather than cross-linking one another:

- `docs/authorization/README.md` — Folder index.
- `docs/authorization/GLOSSARY.md` — Domain terms only (`actor`, `entry point`, `resource`, `operation`, `interaction method`, `permission`, `intent`, `safety`, `liveness`), with zero implementation details.
- `docs/authorization/contract.md` — Generic External Access Contract (`intent(e) ⊆ i(F, a, e) ⊆ allowed(a)`) and worked example, referring to `GLOSSARY.md`.
- `docs/authorization/surface-enforcement.md` — Purely generic guide to enumerating entry points (`.next/` build manifests) and interaction methods in Next.js App Router, with version caveats and browser-boundary limits.
- `docs/authorization/<app>.md` — Dedicated app doc referring only to the glossary.
