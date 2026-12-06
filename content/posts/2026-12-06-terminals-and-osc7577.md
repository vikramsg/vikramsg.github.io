---
title: "Terminals and OSC7577"
date: 2026-12-06
draft: true
---

## IDE 

Terminals are pretty hostile environments.
Its just a blank prompt, so I have to know what commands to run, how to interpret them.
Its also usually not very mouse friendly or has easy support for working with files. 
And yet I love terminals.
There's something powerful about using them, being able to navigate via arcane commands.
But until recently, I didn't spend as much time inside terminals as would seem from the above statements.

As a software developer I usually shied away from my favouriter editor, NeoVim.
I love the feel and customizability of NeoVim but getting productive at it always felt far off.
So I stuck to VSCode. Which had just the right amount of customizability while having saner defaults for productivity.
I always felt in the back of my mind that one day I would figure out how to make NeoVim my main editor but it never quite happened.

## Agents

And then agents came.
First via tab completion.
Naturally, I first experimented with VSCode.
But then moved over to Cursor which clearly had a much better UX.
Having known how hostile terminals were to newcomers, I even made the far too premature claim that Cursor had won.
Clearly I was not prepared for what agents were going to become.
And slowly terminals became hot property.

Because agent harnesses were becoming super powerful, and they lived in the terminal.
Agents love text and the shell, so of course terminals were where they were most powerful.
So, for a brief while it seemed everyone was interested in terminals and maybe terminals would take over.
Of course, I was looking at this very surprised because of my still strong opinion that terminals are hostile!
Now, maybe I can feel more confident about that belief because the Agentic Development Environment or ADE has become a thing. 
They hide the terminal, while letting agents use the same primitives.
And of course having more niceties like having a better chat interface, ability to easily view files that agents generate etc.

## Terminals

If I had to reflect on my past choices and then try to map that to the current situation, I would surely conclude that I was going to chose an ADE.
But actually I am doubling down on terminals for now.
I do think eventually I could get tired of that choice, but right now I don't feel like I can be anywhere as productiv via an ADE as I am in the terminal.
There are probably 2 main reasons for why terminals are my preferred choice right now

1. Agents still feel too early. There are clearly workflows, processes, primitives etc that have not been worked out making ADEs janky
2. Terminals have gotten better and agents have made working with them way easier than it used to be

I am not going to dwell on the first one but let's talk a little bit about 2.
Terminals have traditionally seen very little progress but over the last few years things have been changing.
First, a lot of GPU accelerated terminals popped up like WezTerm, Alacritty etc.
Then Kitty came along and the biggest thing it did was creat a lot of standards like the Kitty Graphics Protocol (KGP) that made it easier to work with images in terminals which had other knock on effects.
And then Ghosty came long which, while being a fine terminal, created `libghostty` meaning a lot of apps could embed it and get nearly the same polish as Ghostty itself.

## OSC7577

Which brings us to one of the cryptic words in the title - `OSC7577`.
Ghostty and more recetly the closed source multiplexer, Rex from [mitchellh](https://github.com/mitchellh) is big on standards.
Ghostty has great KGP support unlike a lot of other modern terminals.
And with Rex, `mitchellh` has been putting a lot of effort into bring more standars in. First [7501](https://mitchellh.com/writing/program-status-osc7501) and now [7577](https://www.superlogical.com/rex/docs/build/program-resume). 
But why is 7577 important? Before that, what is it in the first place?

If the linked post was not obvious, let me walk through an example.
This example will use `opencode` which is the agent CLI I use, but hopefully the same explaination works for any other agent terminal app.
When I open my terminal I start `opencode` by just typing `opencode` and pressing enter.
`opencode` starts as a terminal app, and so inherits all environment variables from the shell.
It uses config stored on the filesystem, interacts with its own SQLite DB and uses the shell to run other CLI tools.
But during all of this, it is blissfully unaware of the terminal it is running in (that's not exactly true but for the purpose of the illustration let's assume its close to true). 
And the terminal is kind of aware that I used literally the text `opencode` to launch it but that's about it.

However, I use an agentic terminal multiplexer - `herdr` via the Herdr app.
So it is more aware. And so is `OpenCode` because `herdr` injects an environment variable into the pane `opencode` is launched from.
Of course it is also aware via skills that apps like `herdr` and `rex` inject, but that skill is not very useful if there was no environment injection.
However, `herdr` only knows that `opencode` is running inside the pane.
It does not by default know which session of `opencode` is running.
So for example, after a session with `opencode`, if you quit, it shows a helpful message like - Resume with `opencode -s ses1241234235`. 
That was the session id that opencode was running.
And herdr does not know it.
So for example, if `herdr` crashes, or your laptop crashes and you restart, `herdr` can bring back all panes exactly as they were, but does not know how to reopen the sessions that you were on.
It can start `opencode` but it does not know it had to do `opencode -s ses1241234235`.
So, for example, [herdr](https://herdr.dev/tui/docs/session-state/) has to build an integration with every single agent that can be resumed.
In effect `herdr` an agent multiplexer has to build custom code for every agent that it supports rather than agent apps supporting the multiplexer they are running on because no standard exists. 
Or existed until `7577`.

With `7577`, the terminal/multiplexer that supports it, injects the environment variable `OSC7577_TOKEN` and the terminal app that supports it, uses it to inject roughly the following

```
ESC ] 7577 ; pid=74877:time=1795543200:<opencode -s ses1241234235> ESC \
```

Note that this is not really what it is doing, but hopefully is a good enough paraphrase to explain the idea.
So now, the terminal knows what session is actually running.
And this is more general than agents.
If NeoVim is running, NeoVim can just say, it was running `nvim /path/to/file`.
And so after a crash, all the terminal has to do is rerun the commands that each app reported and we get a full restore.

### More than just restore

However, as with all such standards, it is more powerful that just allowing restores.
And so I have to go back to the topic I started with.
Agents and why I am preferring to use the terminal to interact with them for now.
One of the things I do a lot, is `fork` an `opencode` session.
Forking means that I take the current state of the covnersation, and create a new session that stops at the current state, while the session I forked from continues.
There are various reasons I do this, for example, not to re-provide instructions while doing a similar but different task, or to do a deepdive while the other session works on completing the task.

The problem with this approach was that the UX was always very awkward.
I would create a new pane split, then start `opencode`, then find the running session, then fork it.
And then start the conversation I was going to have.
By which time I have often forgotten what I wanted to do.
However, I could not figure out a better approach for this.

Until `7577` of course.
Notice the ingredients.
I have a terminal multiplexer, that has shortcuts for splitting panes.
The multiplexer is very customizable so I can assign shortcuts to launch another app in a new split if I so wish.
I have an `opencode -s ses1241234235` session running in a pane.
And `opencode` has a really good API that allows forking sessions via api calls.
So with `7577` the following sequence becomes possible

1. Create a fork script that takes an `opencode` session id and forks it at the current state of conversation.
2. Create a shortcut that lets `herdr` call the fork script and provide the  opencode session it is running  (which it knows because of `7577`)
3. Additionally let the shortcut open the fork in a new split.

And that's it.
I now have a single key combination that on pressing, I get near instant fork of the session and I can start agenting.
Pretty cool, but required lots of pieces to fall in place.

### But apps don't support it yet

Having said all that, most terminal apps don't in fact support `7577` yet.
[OpenCode](https://github.com/anomalyco/opencode/issues/66462) and [Antigravity](https://github.com/google-antigravity/antigravity-cli/issues/1939)
among others don't support it.
So I had to build my own [wrapper](https://github.com/vikramsg/dotfiles/pull/489).
For `opencode` its a bit more involved because both `OpenTUI`, the app `opencode` is built on and `opencode` itself have to support it.
But I based it on `7577` assuming that eventually apps will support it and I can get rid of my wrapper.

## Final thoughts

Having written all those words, I have hopefully convinced you dear reader, that terminals are complicated!
And maybe, your takeaway is to stay away from them.
I would also prefer to not be inside terminals all the time.
Ultimately what I want is for my tools to get out of the way while I build software to solve customer problems.
But instead I often spend a lot of time on tools.

However, I do feel like terminals have progressed rapidly in the last few years to the point that I can see them become genuine app platforms in the near future (but not yet).
And my current belief is that both terminals and ADEs have high friction, therefore the more powerful nature of terminals win out.
