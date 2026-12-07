---
title: "On terminals and OSC7577"
date: 2026-12-06
---

Terminals are pretty hostile environments.
It's just a blank prompt, so I have to know what commands to run, how to interpret them.
It's also usually not very mouse friendly or has easy support for working with files.
And yet I love terminals.
There's something powerful about using them, being able to navigate via arcane commands.
But until recently, I didn't spend as much time inside terminals as would seem from the above statements.

As a software developer I usually shied away from my favourite editor, NeoVim.
I love the feel and customizability of NeoVim but getting productive at it always felt far off.
So I stuck to VSCode. Which had just the right amount of customizability while having saner defaults for productivity.
I always felt in the back of my mind that one day I would figure out how to make NeoVim my main editor but it never quite happened.

### Then there were agents

First there were models that enabled tab completion.
Naturally, I first experimented with VSCode.
Then moved over to Cursor which clearly had a much better UX.
Having known how hostile terminals were to newcomers, I even made the far too premature claim that Cursor had won.
Clearly I was not prepared for what agents were going to become.

However agent harnesses like Claude arrived and they suddenly made terminals important again.
Agents love text and the shell, so of course terminals were where they were most powerful.
For a brief while it seemed everyone was interested in terminals and maybe terminals would take over.
Of course, I was looking at this very surprised because of my still strong opinion that terminals are hostile!
More recently that belief seems to be right, since Agentic Development Environemnts (ADE) seem to be taking off.

### Terminals

However, I don't really like ADE's.
Instead I am doubling down on terminals for now.
I do think eventually I would get tired of that choice, but right now I don't feel like I can be anywhere near as productive via an ADE as I am in the terminal.
There are probably 2 main reasons for why terminals are my preferred choice right now

1. Agents still feel too early. There are clearly workflows, processes, primitives, etc. that have not been worked out making ADEs janky
2. Terminals have gotten better and agents have made working with them way easier than it used to be

I am not going to dwell on the first one but let's talk a little bit about 2.
Terminals have traditionally seen very little progress but over the last few years things have been changing.
However, in recent years a lot of GPU accelerated terminals popped up like Kitty, WezTerm, Alacritty etc which made terminals really fast.
Kitty was especially important since it created a lot of standards like the Kitty Graphics Protocol (KGP) that made it easier to work with images in terminals which had other knock-on effects.
And then Ghostty came along which, while being a fine terminal, created `libghostty` meaning a lot of apps could embed it and get nearly the same polish as Ghostty itself.

### OSC7577

Which brings us to one of the cryptic words in the title - `OSC7577`.
Ghostty and more recently the closed source multiplexer, Rex from [mitchellh](https://github.com/mitchellh) are big on standards.
Ghostty has great KGP support unlike a lot of other modern terminals.
And with Rex, `mitchellh` has been putting a lot of effort into bringing more standards in. 
First [7501](https://mitchellh.com/writing/program-status-osc7501) and now [7577](https://www.superlogical.com/rex/docs/build/program-resume). 
But why is 7577 important? Before that, what is it in the first place?

If the linked post was not obvious, let me walk through an example.
This example will use `opencode` which is the agent CLI I use, but hopefully the same explanation works for any other agent terminal app.
When I open my terminal I start `opencode` by just typing `opencode` and pressing enter.
`opencode` starts as a terminal app, and so inherits all environment variables from the shell.
It uses config stored on the filesystem, interacts with its own SQLite DB and uses the shell to run other CLI tools.
But during all of this, it is blissfully unaware of the terminal it is running in (that's not exactly true but for the purpose of the illustration let's assume it's close to true). 
And the terminal is kind of aware that I used literally the text `opencode` to launch it but that's about it.

However, I use an agentic terminal multiplexer - `herdr` via the Herdr app.
So it is more aware of terminal apps running within it. 
And so is `OpenCode` because `herdr` injects an environment variable into the pane `opencode` is launched from.
Of course it is also aware via skills that apps like `herdr` and `rex` inject, but that skill is not very useful if there was no environment injection.
However, `herdr` only knows that `opencode` is running inside the pane.
It does not by default know which session of `opencode` is running.
So for example, after a session with `opencode`, if you quit, it shows a helpful message like - Resume with `opencode -s ses1241234235`. 
That was the session id that opencode was running.
And herdr has no awareness of that session id.
So for example, if `herdr` crashes, or your laptop crashes and you restart, `herdr` can bring back all panes in the correct layoyt, but does not know how to reopen the sessions that you were on.
It can start `opencode` but it does not know it had to do `opencode -s ses1241234235`.
To get around this issue, [herdr](https://herdr.dev/tui/docs/session-state/) has to build an integration with every single agent that can be resumed.
In effect `herdr`, an agent multiplexer, has to build custom code for every agent that it supports rather than agent apps supporting the multiplexer they are running on because no standard exists. 
Or existed until `7577`.

With `7577`, the terminal/multiplexer that supports it, injects the environment variable `OSC7577_TOKEN` and the terminal app that supports it, uses it to inject roughly the following

```
ESC ] 7577 ; pid=74877:time=1795543200:<opencode -s ses1241234235> ESC \
```

Note that this is not really what it is doing, but hopefully is a good enough paraphrase to explain the idea.
So now, the terminal knows what session is actually running.
The standard is in fact useful not just for agents.
If NeoVim is running, NeoVim can just say, it was running `nvim /path/to/file`.
And so after a crash, all the terminal has to do is rerun the commands that each app reported and we get a full restore.

#### More than just restore

However, as with all such standards, it is more powerful than just allowing restores.
And so I have to go back to the topic I started with.
Agents and why I am preferring to use the terminal to interact with them for now.
One of the things I do a lot, is `fork` an `opencode` session.
Forking means that I take the current state of the conversation, and create a new session that stops at the current state, while the session I forked from continues.
There are various reasons I do this, for example, not to re-provide instructions while doing a similar but different task, or to do a deep dive while the other session works on completing the task.

The problem with this approach was that the UX was always very awkward.
I would create a new pane split, then start `opencode`, then find the running session, then fork it.
And then start the conversation I was going to have.
By which time I often forget what I wanted to do in the first place.
However, I could not figure out a better approach for this.

Until `7577` of course.
Notice the ingredients.
I have a terminal multiplexer, that has shortcuts for splitting panes.
The multiplexer is very customizable so I can assign shortcuts to launch another app in a new split if I so wish.
I have an `opencode -s ses1241234235` session running in a pane.
And `opencode` has a really good API that allows forking sessions via api calls.
So with `7577` the following sequence becomes possible

1. Create a fork script that takes an `opencode` session id and forks it at the current state of conversation.
2. Create a shortcut that lets `herdr` call the fork script and provide the opencode session it is running (which it knows because of `7577`)
3. Additionally let the shortcut open the fork in a new split.

And that's it.
I now have a single key combination that on pressing, I get near instant fork of the session and I can start agenting.
Pretty cool, but required lots of pieces to fall in place.

{{< figure src="/images/terminals-and-osc7577/single-pane.webp"
    alt="OpenCode session in a single Herdr pane"
    caption="An OpenCode session in a single Herdr pane" >}}

{{< figure src="/images/terminals-and-osc7577/forked-split.webp"
    alt="The same session forked into a new split with one shortcut"
    caption="Pressing `Cmd+Shift+F` forks the session into a new split" >}}

#### But apps don't support it yet

Having said all that, most terminal apps don't in fact support `7577` yet.
[OpenCode](https://github.com/anomalyco/opencode/issues/66462) and [Antigravity](https://github.com/google-antigravity/antigravity-cli/issues/1939)
among others don't support it.
So I had to build my own [wrapper](https://github.com/vikramsg/dotfiles/pull/489).
For `opencode` it's a bit more involved because both `OpenTUI`, the library `opencode` is built on, and `opencode` itself have to support it.
But I based it on `7577` assuming that eventually apps will support it and I can get rid of my wrapper.

### Final thoughts

Having written all those words, I have hopefully convinced you dear reader, that terminals are complicated!
And maybe, your takeaway is to stay away from them.
I would also prefer to not be inside terminals all the time.
Ultimately what I want is for my tools to get out of the way while I build software to solve customer problems.
But instead I often spend a lot of time on tools.

However, I do feel like terminals have progressed rapidly in the last few years to the point that I can see them become genuine app platforms in the near future (but not yet).
And my current belief is that both terminals and ADEs have high friction, therefore the more powerful nature of terminals wins out.

## PS

The entire blog post was written by me!
I used an agent to find me all reference links and to add captions to the images.
