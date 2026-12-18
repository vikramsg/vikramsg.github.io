---
title: "Evals are hard"
date: 2026-12-18
---

Evals are not straightforward. There are lots of things to think about but the results can often be rewarding.

How do we sandbox. We want to provide enough for the experiment to run, but no more.
Often this loads to creating elaborate simulation environments.
Then the question often becomes like the question about mocking in tests: What is being tested, behaviour or the mocks?

The other issue is to make the eval about generalized changes not specific changes.
If the agent keeps doing the right thing with a tool, is the problem the tool or how the agent thinks about using the tool.
If we don't make it generalized, then we could end up with a rule for each tool, maybe each option in the tool.
But if we go general enough, maybe we fix a wider set of problems.

Evals is also interesting because it kind of is a glimpse into how agents think.
I can often change agent context because I am angry and so do broad statements like "Do not do this" or "Stop using that tool".
But eval results can actually tell us `why` the agent is doing it a certain way.
Which is a whole lot more interesting than the emotional response.
