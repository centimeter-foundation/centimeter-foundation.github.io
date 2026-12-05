# CHOOSING A CLAUDE MODEL AND EFFORT LEVEL

This document summarizes three Claude Academy tutorials. The first deals with the choice of model, while the other two explain the effort setting in Claude chat and Cowork, and in Claude Code.

## 1. Choosing a Claude model for work

Source: [Choosing a Claude model for work](https://academy.claude.com/tutorials/choosing-a-claude-model-for-work)

### The four models

Claude is offered as four models, namely Fable, Opus, Sonnet and Haiku, which differ in capability, speed and consumption of usage limits. Free plans include Haiku and Sonnet, and paid plans add Opus together with more usage. Access to Fable depends on the plan, and some plans run it on usage credits.

### When to change the model or effort

Opus is the recommended starting point for most knowledge work and coding. Two settings can then be adjusted: the model, which determines the level of capability, and effort, which determines how hard the model works.

- Raise effort or move to a more capable model when results fall short.
- Lower them when the output is more than the task needs.
- Change one setting at a time, beginning with effort.

Higher effort uses more of the usage limit. A more capable model is not always more expensive, however, because it can cost less per finished task on long or difficult work.

To judge a task, consider how long it would take without AI and how clearly a correct result can be defined. The stakes and the required response speed also matter.

### Practical test and later review

The suggested exercise is to run one bounded task and one long task on both Opus and Sonnet. The number of turns needed to reach a usable result is then compared, and the stronger model for each type of work is kept. Common tasks should be reviewed again when new models appear, including a check on whether a more capable model can reach the same result at lower effort.

## 2. Effort settings in Claude chat and Cowork

Source: [How to select the right effort setting for Claude Cowork and chat](https://academy.claude.com/tutorials/how-to-select-the-right-effort-setting-for-claude-cowork-and-chat)

Effort controls how much work Claude does before answering, which includes thinking, tool calls and self-checking. A higher level produces more thorough work, whereas a lower level gives a quicker and more direct response that uses fewer tokens. This matters because usage limits on claude.ai are measured in tokens.

### Lowering effort or switching models

Lowering effort on a newer frontier model keeps its core capabilities, but moving to an older or smaller model reduces capability as well as cost. For this reason, lower effort should be tried before a smaller model. A frontier model that finishes in one attempt can also be cheaper overall than a less expensive model that needs several follow-up requests.

### Finding the right level

A simple method is to run regular tasks at the default level and then one level lower, comparing speed, completeness and the amount of revision required.

| Effort level | Typical signs |
|---|---|
| Too low | Missed instructions or unfinished work |
| Too high | Long answers, work beyond the request or excessive checking |
| Suitable | The task is finished in one or a few turns |

## 3. Effort levels in Claude Code

Source: [Choosing the right effort level in Claude Code](https://academy.claude.com/tutorials/choosing-the-right-effort-level-in-claude-code)

In Claude Code, effort controls the resources spent on a task, such as tool calls, tokens and time. It does not change what the model knows, since the capability limit is set by the choice of model.

If effort is too low, the model may stop early and require further prompts, which often costs more in the end. If it is too high, responses become slower and use extra tokens, and the model may overthink or take on tasks that were not assigned.

### Adjusting the level

The default is tuned for each model and is the place to start. Changes should be made one level at a time, downward for simple tasks and upward for long, multi-step work or results that are hard to verify. A different model is only needed when more effort does not solve the problem, and effort should return to the default after the switch.

### Ways to set effort

| Method | Note |
|---|---|
| `--effort` flag | Applies to one session |
| `/effort` | The setting persists, and `/effort auto` resets it |
| `/model` | Provides an effort slider |
| `effortLevel` | Set in the settings |
| `CLAUDE_CODE_EFFORT_LEVEL` | Environment variable |
| `effort` | Set in the frontmatter of a skill or subagent |

Max effort lasts only for the current session unless it is set through the environment variable. On Enterprise plans, an administrator can limit the available effort level.

The tutorial's example runs the same prompt, a script converting CSV to JSON, at low, default and maximum effort. The token counts of the three runs are then compared using `/usage`.

## KEY POINTS

All three tutorials treat model and effort as separate choices. The common advice is to begin with the recommended or default setting, check the output, and change one thing at a time. Cost is best judged by the finished task, not by the price of each token alone.
