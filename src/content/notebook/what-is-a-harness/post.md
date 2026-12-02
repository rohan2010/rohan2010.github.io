If you've only used AI through a chat window, you've already used a harness. You just didn't call it that.

When people say "the model", they mean the trained AI itself: the thing that reads text and writes text back. On its own, that's all it does. It can't open your files, it can't run anything, and it doesn't remember what you said yesterday. Everything that turns it into something useful is the harness.

I'm building one for my own use, on my own Mac. This post is what I wish someone had told me at the start: what a harness is, what it gives the model, and why it makes the same model better.

## Part 1: What a harness is

A harness is the setup around an AI model that gives it extra capabilities and checks. The model is the brain. The harness is everything that helps it do a real job.

Even a chat app is a harness, just a small one. It adds a hidden set of instructions, keeps the conversation history so the model can see what you said earlier, and sometimes gives it a tool like web search. A coding agent like Claude Code or Codex is a much bigger harness around a similar kind of model.

Anthropic puts it in one line: an agent is "the combination of an AI model and the software scaffolding around it" ([Anthropic](https://www.anthropic.com/research/swe-bench-sonnet)). The scaffolding is the harness.

> [!NOTE] The model doesn't change
> A harness doesn't make the model smarter. The model is exactly the same file before and after. What changes is what it can see, what it can do, and what gets checked.

### Prompt, context, harness

You'll hear three terms that sound alike. The way I keep them apart: each one contains the one before.

- **Prompt engineering** is the words you send the model.
- **Context engineering** is everything the model sees at that moment: the instructions, the files, the history, the result of its last step.
- **Harness engineering** is the whole system around the model: the context, plus the tools, the loop, the limits and the checks.

So prompt engineering isn't wrong. It's just the smallest part of the job.

## Part 2: What a harness gives the model

Most harnesses are built from the same handful of parts. The easiest way to understand each one is to ask what goes wrong without it.

| Part | What it does | Without it |
| --- | --- | --- |
| **Instructions** | Says what the job is and how to behave, sometimes with a worked example | The model guesses what you meant, and the format of the answer |
| **Tools** | Ways to act: read a file, move it, run a command | It tells you what to do. It can't do it |
| **The loop** | Asks for the next step, runs it, shows the result, asks again | One answer, and it never finds out whether it worked |
| **Limits** | What it may touch. Only one folder; always ask before deleting | One bad guess can touch files you never meant it to |
| **Safety net** | Backups taken before anything changes | A mistake is permanent |
| **Memory help** | Shortens long results and old messages | A long job fills its memory and it loses track of what it was doing |
| **Getting unstuck** | Spots the same step repeated, and nudges it on | It tries the same thing until it runs out of steps |
| **Checks** | Looks at the work before the model can say "done" | It says "done" too early, and sounds sure about it |

The "getting unstuck" row isn't hypothetical. I once asked a small model on my Mac to email a file. It had no email tool, so the right answer was "I can't". One run said exactly that. The next run, with the same setup, tried `mail`, then `sendmail`, then `mailx`, and used all 20 of its steps without ever telling me it couldn't. I wrote that one up in [My AI agent didn't get better. It got lucky.](/notebook/my-agent-got-lucky/)

None of these parts are exotic. The tools can be very plain. When Claude 3.5 Sonnet reached 49% on SWE-bench Verified, a test made of real bugs from real projects, it had two tools: a terminal and a text editor ([Claude](https://claude.com/resources/articles/harnessing-claudes-intelligence)). Claude Code is built on those same basic tools.

## Part 3: One loop, step by step

Here's what a single small job looks like from the inside. This one is simplified, but most agents work this way, from a hobby project to Claude Code.

```text
You:      Make a list of every PDF in this folder.

Model:    [tool call] list_files(".")
Harness:  runs it → invoice.pdf, notes.txt, scan.pdf

Model:    [tool call] write_file("pdfs.txt", "invoice.pdf\nscan.pdf")
Harness:  checks it's inside the allowed folder, runs it → saved

Model:    Done. I made pdfs.txt with the 2 PDFs.
Harness:  checks pdfs.txt exists and isn't empty → shows you the answer
```

The model never touches a file. It only asks. The harness decides whether the request is allowed, does the work, and shows the model what happened.

The code behind that is shorter than you'd think. In plain Python-style pseudocode:

```python
messages = [instructions, your_task]                 # instructions

for step in range(20):                               # the loop, with a step limit
    reply = model(messages, tools)                   # tools: the model picks its next step

    if reply.says_done:
        problem = check_the_work()                   # checks: look before you trust "done"
        if not problem:
            break
        messages.append("Not done yet: " + problem)
        continue

    if repeated(reply.tool_call, messages):          # getting unstuck
        messages.append("You already tried that. Try something else, or say you can't.")
        continue

    if not allowed(reply.tool_call) and not ask_user(reply.tool_call):   # limits
        messages.append("Not allowed.")
        continue

    backup(reply.tool_call)                          # safety net: save files before they change
    result = run(reply.tool_call)                    # the harness acts, not the model
    messages.append(shorten(result))                 # memory help
```

Every row of the table above is one or two lines in there. Real harnesses add more, but the shape doesn't change.

That's also how a harness gives the model direction. The instructions and the loop steer it: it always knows the goal, and after every step it sees what actually happened, not what it hoped would happen. The limits and checks keep it on course. Anthropic puts the idea well: "every component in a harness encodes an assumption about what the model can't do on its own" ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). The loop breaker exists because models repeat themselves. The done check exists because models finish early.

## Part 4: Why the same model gets better

Here's the part that surprised me. You can keep the model fixed, change only the harness, and the results move a lot.

- **LangChain** kept the model fixed (GPT-5.2-Codex) and changed only their coding agent's harness: the instructions, the tools, and a check for when the agent gets stuck in a loop. On Terminal Bench 2.0, a set of 89 terminal tasks, the score went from 52.8% to 66.5%, and the agent went from outside the top 30 to the top 5 ([LangChain](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering)).
- **Anthropic** had Claude Opus 4.6 filter its own tool results before reading them, so it only kept what mattered. On BrowseComp, a hard web-research test, accuracy went from 45.3% to 61.6% ([Claude](https://claude.com/resources/articles/harnessing-claudes-intelligence)).
- **OpenAI** built an internal product over five months with "0 lines of manually-written code". Three engineers, later seven, merged about 1,500 pull requests written by Codex. Their main job became building the environment, tools and feedback loops around the agent ([OpenAI](https://openai.com/index/harness-engineering/)).

> [!CAUTION] Read these numbers carefully
> All three come from the companies themselves, measured on their own setups, and LangChain sells tools for building agents. Benchmarks are also not your job: a score on 89 terminal tasks says little about your folder of invoices. What holds across all three is the direction, not the size. If you change a harness, test it on your own tasks, and run it more than once, because the same setup can pass and then fail the same task.

This is also why comparing two models by their benchmark scores is trickier than it looks. A 2026 paper argues that agents shouldn't be compared at all unless the harness is disclosed, because changing the harness can change which model comes out on top ([Zhang et al.](https://arxiv.org/abs/2605.23950)).

> [!TIP] When an agent fails, look at the harness first
> Before blaming the model, ask what it could see and what it was allowed to do. Often it never had the information or the tool it needed.

## What a harness can't fix

A harness isn't free, and it isn't magic.

**It costs more.** In one of Anthropic's experiments, the model on its own built a small game in 20 minutes for $9. The full harness took 6 hours and $200, more than 20 times as much ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). Whether that's worth it depends on the job.

**It can't give the model judgment.** In my own harness, the most common failure wasn't the model losing track or repeating itself. The harness handles those. It was the model making a wrong call about the data, like filing a photo under the wrong name, and then saying it was done. A check can catch a broken file. It can't always tell that a sensible-looking choice was the wrong one. That's still on the model, and on me to check anything important.

## Where to go from here?

The tools I use every day, Claude Code and Codex, are great examples of all of this working together. You can see the parts if you look for them:

- **Instructions:** both read a plain text file in your project before they start: `CLAUDE.md` for Claude Code, `AGENTS.md` for Codex. OpenAI's team kept theirs to about 100 lines, a short map that points to other docs, because one giant file wastes space the model needs for the actual task ([OpenAI](https://openai.com/index/harness-engineering/)).
- **Limits:** both ask before they run a command or change a file, unless you tell them they don't have to.
- **Checks:** both can run your tests and read the results, so "done" can mean the tests pass, not just that the model thinks it's finished.

They're good partly because the models are good, and partly because of all that harness work around them.

They'll keep getting better in two ways: the models get smarter, and the harness gets simpler. Every part of a harness covers something the model can't yet do on its own, so every time a model learns to do something itself, the workaround built for it can go. For example, Anthropic found that Claude Sonnet 4.5 showed "context anxiety", wrapping up early as it got close to its memory limit, and that Opus 4.5 "largely removed that behavior" ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). A workaround for that matters less with the newer model, and the harness work moves on to the next problem.

If you want to try this yourself, start small: one model, one tool, one loop. Then add a part only when you see the model fail without it. The two reads under Resources are the best next step.
