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
