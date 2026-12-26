
# code-architect

This repo implements command `/code-architect` for opencode.

The reason for its existence is an experiment to provide a smallscale "Software Factory"
using Local LLM and limited local GPU resources.

A single task that is too complex for a 128k token context, may be better conquered if it can
be split up into seperate modular tasks.

See the "demo" section below, for a sample spec that is unreliably implemented using
vanilla opencode, but is more reliably generated using /code-architect

## How does it work?

The `/code-architect` command looks in the current directory for a file named "spec".
It will then split up the spec file into smaller files, suitable for easier parsing by agents.
It will then run individual agents, sequentially, for each generated file.
The agent includes unit testing.


## Calling the command

In opencode, just type `/code-architect` in the directory with your "spec" file.
(it will tab-autocomplete)

Warning: This will work best with a specification that is a list of functionality to implement.
It will create a seperate file, "spec-global" for things that must be true of all subfunctions.
However, if the contents of this file end up being more than 1000 tokens, the algorithm will
likely not function properly


## Installing

To use /code-architect, opencode has to be able to find the files under .opencode/

To install it for yourself globally:

    mkdir -p ~/.config/opencode
    cp -r .opencode/agents .opencode/commands ~/.config/opencode/


Or for a single project:

    # Just use this repo!
    # clone it to whereever you like, then do
    cp /path/to/your/spec  spec


## spec-global

"spec-global" is a special extraction of global rules from the original spec file. It will be
included by all agents

It is the one dynamic file that is reasonably expected to be human edited. There are two reasons you might
consider this:

a) You know ahead of time that you want to hand-create some kind of global context for the agents,
that is either more detailed, or less detailed, than what might be drawn out of the full spec

b) You have already run the code-architect once, and want to put in a particular constraint before re-running

If spec-global exists, the command asks whether to use it or regenerate it.

## Demo spec files

I've provided a sample demo target,to write a text based "aquarium" program.

Copy "sample-spec-(language)" to "spec", then start up opencode, and do /code-architect

The following were timed on my rtx 4090, with 128k token context, using
Qwen4 UD_Q4_K_M

| Language | time to gen |
| --- | --- |
|  golang | 36m |
|  java   | 45m |
|  python | 23m |
|  C      | 24m |

Note that each sample spec file does have some language-specific tuning. So,
some of the time difference is probably due to that.
Be careful when you write your own spec files. 
It matters a LOT to the final results, how well you write your spec files.
Garbage in, garbage out, as they say.

(high end models like Claude Opus and GPT Astra/Sol are good things to use if thats an option for you)

I would be interested in seeing other people's demo spec files too!

## Building your owm spec files

The full `sample-spec-lang` files originally started as a smaller, simpler file:
`sample-spec-simple`

I had AI augment it with likely helpful details for each language. This is probably a good pattern to follow:
Write up a simple spec of how you would like your own program to behave. Then once you have that settled,
augment it with specific implementation choices relevant to your implementation.


## Tuning target

This was developed using Qwen4 Q4, on a 24GB vram card, so it presumes you want to fit into
128k token context. If that isnt your boundary, you may want to tweak the hardcoded "1000 words" limit
in 
[.opencode/agents/code-architect/sort.md](.opencode/agents/code-architect/sort.md)

# See also

If you dont already have opencode and a nice LLM like Qwen4 installed on your machine, try using my
installer wrapper at:

[https://github.com/ppbrown/local-llm](https://github.com/ppbrown/local-llm)
