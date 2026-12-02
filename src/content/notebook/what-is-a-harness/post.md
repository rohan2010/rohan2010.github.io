If you've only used AI through a chat window, you've already used a harness. You just didn't call it that.

When people say "the model", they mean the trained AI itself: the thing that reads text and writes text back. On its own, that's all it does. It can't open your files, it can't run anything, and it doesn't remember what you said yesterday. Everything that turns it into something useful is the harness.

I'm building one for my own use, on my own Mac. This post is what I wish someone had told me at the start: what a harness is, what it gives the model, and why it makes the same model better.

## Part 1: What a harness is

A harness is the setup around an AI model that gives it extra capabilities and checks. The model is the brain. The harness is everything that helps it do a real job.

Even a chat app is a harness, just a small one. It adds a hidden set of instructions, keeps the conversation history so the model can see what you said earlier, and sometimes gives it a tool like web search. A coding agent like Claude Code or Codex is a much bigger harness around a similar kind of model.

Anthropic puts it in one line: an agent is "the combination of an AI model and the software scaffolding around it" ([Anthropic](https://www.anthropic.com/research/swe-bench-sonnet)). The scaffolding is the harness.

> [!NOTE] The model doesn't change
> A harness doesn't make the model smarter. The model is exactly the same file before and after. What changes is what it can see, what it can do, and what gets checked.

## Part 2: What a harness gives the model

Most harnesses are built from the same handful of parts.

- **Instructions:** what the job is and how to behave, sometimes with a worked example to copy.
- **Tools:** ways to act, not just talk: read a file, move it, run a command.
- **One step at a time:** the harness asks the model for its next step, runs it, and shows it the result. Then it asks again. This loop is what makes a chatbot into an agent.
- **Limits:** what the model is allowed to touch. For example, only one folder, and it always has to ask before deleting anything.
- **A safety net:** backups, so a mistake can be undone.
- **Memory help:** shortening long results and old messages so the model doesn't lose track.
- **Getting unstuck:** noticing when the model repeats the same thing, and nudging it to move on.
- **Checks:** before the model says "done", the harness looks at the work and sends it back if something's wrong.

None of these are exotic. The tools can be very plain. When Claude 3.5 Sonnet reached 49% on SWE-bench Verified, a test made of real bugs from real projects, it had two tools: a terminal and a text editor ([Claude](https://claude.com/resources/articles/harnessing-claudes-intelligence)). Claude Code is built on those same basic tools.

## Part 3: How it gives the model direction

A model left alone answers the question in front of it and stops. A harness gives it a direction and keeps it on course.

The **instructions** and the **step-by-step loop** steer. The model always knows what the goal is, and after every step it sees what actually happened, not what it hoped would happen.

The **limits** and **checks** keep it on course. Limits stop it from doing damage while it's still figuring things out. Checks stop it from saying "done" when it isn't.

The best way I've found to think about it comes from Anthropic: "every component in a harness encodes an assumption about what the model can't do on its own" ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). The loop breaker exists because models repeat themselves. The done check exists because models finish early. Each part of the harness covers a gap in the model.

## Part 4: Why the same model gets better

Here's the part that surprised me. You can keep the model fixed, change only the harness, and the results move a lot.

- **LangChain** kept the model fixed (GPT-5.2-Codex) and changed only their coding agent's harness: the instructions, the tools, and a check for when the agent gets stuck in a loop. On Terminal Bench 2.0, a set of 89 terminal tasks, the score went from 52.8% to 66.5%, and the agent went from outside the top 30 to the top 5 ([LangChain](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering)).
- **Anthropic** had Claude Opus 4.6 filter its own tool results before reading them, so it only kept what mattered. On BrowseComp, a hard web-research test, accuracy went from 45.3% to 61.6% ([Claude](https://claude.com/resources/articles/harnessing-claudes-intelligence)).
- **OpenAI** built an internal product over five months with "0 lines of manually-written code". Three engineers, later seven, merged about 1,500 pull requests written by Codex. Their main job became building the environment, tools and feedback loops around the agent ([OpenAI](https://openai.com/index/harness-engineering/)).

This is also why comparing two models by their benchmark scores is trickier than it looks. A 2026 paper argues that agents shouldn't be compared at all unless the harness is disclosed, because changing the harness can change which model comes out on top ([Zhang et al.](https://arxiv.org/abs/2605.23950)).

> [!TIP] When an agent fails, look at the harness first
> Before blaming the model, ask what it could see and what it was allowed to do. Often it never had the information or the tool it needed.

## What a harness can't fix

A harness isn't free, and it isn't magic.

**It costs more.** In one of Anthropic's experiments, the model on its own built a small game in 20 minutes for $9. The full harness took 6 hours and $200, more than 20 times as much ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). Whether that's worth it depends on the job.

**It can't give the model judgment.** In my own harness, the most common failure wasn't the model losing track or repeating itself. The harness handles those. It was the model making a wrong call about the data, like filing a photo under the wrong name, and then saying it was done. A check can catch a broken file. It can't always tell that a sensible-looking choice was the wrong one. That's still on the model, and on me to check anything important.

## Where to go from here?

The tools I use every day, Claude Code and Codex, are great examples of all of this working together. They're good partly because the models are good, and partly because a lot of careful harness work sits around those models.

They'll keep getting better in two ways: the models get smarter, and the harness gets simpler. Every part of a harness covers something the model can't yet do on its own, so every time a model learns to do something itself, the workaround built for it can go. For example, Anthropic found that Claude Sonnet 4.5 showed "context anxiety", wrapping up early as it got close to its memory limit, and that Opus 4.5 "largely removed that behavior" ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). A workaround for that matters less with the newer model, and the harness work moves on to the next problem.

If you want to try this yourself, start small: one model, one tool, one loop. Then add a part only when you see the model fail without it. The two reads under Resources are the best next step.
