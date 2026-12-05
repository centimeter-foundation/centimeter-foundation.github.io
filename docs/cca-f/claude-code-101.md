# Claude Code 101 - Study Guide

The guide covers all 12 lessons in four sections. Each summary follows the course, while the **Tips, Tricks & Advanced Knowledge** parts also draw on the official documentation and general practice.

**Section 1: What is Claude Code?** (Lessons 1–2) · **Section 2: Your first prompt** (Lessons 3–4) · **Section 3: Daily workflows** (Lessons 5–7) · **Section 4: Customizing Claude Code** (Lessons 8–12)

---

## Lesson 1: What is Claude Code?

* **Core Objective:** Define Claude Code as an agentic coding tool and set out what it can do and where its limits are.
* **Key Takeaways:**
  * **Agentic tool:** It reads a codebase, edits files, runs commands, searches the web and connects to developer tools, so code does not need to be copied into a chat window.
  * **Agent:** An agent runs a language model in a loop and takes actions toward a defined goal.
  * **Availability:** Terminal, VS Code, JetBrains IDEs, the desktop app and the web.
  * **Three things to manage:** The **context window** (limited working memory), **permissions** (how much oversight remains) and **mistakes** (misread intent, bugs, over-engineering).

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** In an unfamiliar repository, start with a question such as "How does a login request travel through this code?" The answer is easy to check and shows how well Claude has understood the project before any file changes.
* **Advanced Concept:** Over-engineering is easier to prevent than to remove. State the boundary in the prompt, for example "change only the validation function and add no new dependencies".

---

## Lesson 2: How Claude Code works

* **Core Objective:** Explain the agentic loop, context, tools and permission modes that drive each session.
* **Key Takeaways:**
  * **Agentic loop:** Gather context, act, check the result, then either stop or try again. The user can interrupt or redirect at any point.
  * **Context window:** It holds the conversation, file contents and command output, and is compacted when it fills up.
  * **Tools:** They allow the model to perform actions instead of only returning text.
  * **Permission modes:**

| Mode | Behaviour | Suitable for |
|---|---|---|
| **Manual** | Asks before file edits and shell commands | Sensitive or unfamiliar code |
| **Auto-accept** | Edits files and runs common filesystem commands (`mkdir`, `mv`, `rm`) without asking | Changes that will be reviewed afterwards |
| **Plan mode** | Explores and proposes a plan without editing source files | Complex or multi-step work |
| **Auto mode** | Runs with few prompts while a classifier screens actions | Long tasks |

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** Give Claude a way to check its own work, such as a test command, a type check or an expected output. The verification step of the loop is only as good as the signal it receives.
* **Advanced Concept:** Auto-accept includes `rm`, so it is not limited to harmless edits. **Permission rules** add a firmer layer: they are evaluated as deny, then ask, then allow, and a deny rule still applies in every mode. A typical `.claude/settings.json` entry:

```json
{
  "permissions": {
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./secrets/**)"]
  }
}
```

---

## Lesson 3: Installing Claude Code

* **Core Objective:** Install Claude Code on the chosen platform and select the interface that fits the workflow.
* **Key Takeaways:**
  * **Access:** Requires a paid Claude plan, a Claude Console account or a supported cloud provider. The free plan is not included.
  * **Terminal install:**

| Platform | Command |
|---|---|
| macOS, Linux, WSL | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Windows PowerShell | `irm https://claude.ai/install.ps1 \| iex` |
| Windows CMD | `curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd` |
| Homebrew | `brew install --cask claude-code` |
| winget | `winget install Anthropic.ClaudeCode` |

  * **First run:** `cd` into the project, run `claude`, then pick a theme and sign in.
  * **Other interfaces:** VS Code uses the Anthropic extension. JetBrains needs the terminal install plus the Marketplace plugin. The desktop app bundles Claude Code, and the web version at `claude.ai/code` works with GitHub repositories only.
  * **Choosing:** Terminal receives new features first, IDEs keep work close to the editor, desktop suits background tasks and web suits remote GitHub work.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** Homebrew and winget installs do not update automatically by default, so upgrade them on a regular basis. If `claude` is not found right after installing, open a new terminal first.
* **Advanced Concept:** The launch directory sets what Claude can access, including all subfolders. Start it in the project root, not in the home folder, to keep unrelated files out of reach.

---

## Lesson 4: Your first prompt

* **Core Objective:** Write a clear first request and choose a suitable level of oversight.
* **Key Takeaways:**
  * **Be descriptive:** Say what should change and what the result should look like.
  * **Switch modes:** `Shift + Tab` cycles through permission modes, including Plan Mode. No single mode is correct for every task.
  * **Plan Mode:** Claude investigates, may ask questions and returns a plan before source files are edited.
  * **Review:** Read the plan before accepting it, then check what was changed and why.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** A useful prompt names the **goal**, **location**, **constraints** and **definition of done**. For example: "Add a dark mode toggle to the header. Reuse the existing color variables, add no libraries, and keep the choice after a page reload."
* **Advanced Concept:** Treat the list of files in a plan as an early warning. A missing or unexpected file usually points to a wrong assumption. Press `Esc` to stop and redirect if the work starts to drift.

---

## Lesson 5: The explore → plan → code → commit workflow

* **Core Objective:** Follow a four-stage workflow that reduces rework compared with coding immediately.
* **Key Takeaways:**
  * **Explore:** Use Plan Mode so Claude can read the relevant files and gather context.
  * **Plan:** Review and revise before any code exists, which is the cheapest point to change direction. Include **success criteria**.
  * **Code:** Let Claude work through the plan, with tools such as a reliable test suite or Claude in Chrome (for web interfaces) to test the result.
  * **Commit:** Test the change personally, run a subagent reviewer with fresh context, then have Claude draft a commit message in the team's style.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** Ask for a failing test that describes the new behaviour, confirm that it fails for the expected reason, and only then ask for the implementation. If the same problem keeps returning, record the fix in `CLAUDE.md`.
* **Advanced Concept:** A flaky or weak test gives false confidence, and Claude may stop too early. Begin from a clean Git state so the whole change is easy to inspect or discard. A very small fix, such as a typo, rarely needs the full planning stage.

---

## Lesson 6: Context management

* **Core Objective:** Keep the limited context window focused during long sessions.
* **Key Takeaways:**
  * **Automatic compaction** summarizes the session near the limit, and some details can be lost.
  * **Commands:**
    * `/compact` summarizes and continues, best in the middle of a feature.
    * `/clear` starts fresh, best before an unrelated task.
    * `/context` shows what is using the space.
  * **Saving space:** Write specific prompts, disable unused MCP servers and delegate side research to subagents.
  * **Lasting information** belongs in `CLAUDE.md`.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** Compact at a natural break and say what to keep, for example `/compact keep the API design decisions and the failing test`.
* **Advanced Concept:** Repeated corrections leave the wrong attempt in context, where it can influence later answers. Using `/rewind` to return to the point before the bad turn, then rephrasing, often works better.

---

## Lesson 7: Code review

* **Core Objective:** Check changes through a personal diff review and an independent review from a clean context.
* **Key Takeaways:**
  * **Read the real diff** with `/diff`, not only Claude's summary.
  * **Watch for:** unrequested edits, weakened or deleted tests, unnecessary dependencies and hard-coded URLs or keys.
  * **Undo:** `/rewind` (or `Esc` twice on an empty prompt) can restore code and conversation.
  * **Second opinion:** `/code-review` reports findings from a clean context and edits nothing unless asked.
  * **Triage:** **Fix now**, **ask why** or **leave it**. Require evidence, such as test output, for each fix.
  * **Depth:** Large, sensitive or destructive changes need closer human and Claude review.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** The review can be narrowed to a target, such as `/code-review src/auth` or `/code-review main...my-feature`.
* **Advanced Concept:** `/rewind` is not version control. It tracks edits made by Claude's file tools, so a file changed only by a shell command stays changed. Subagent edits are not restored either, and neither are all edits from a background `/code-review --fix`. Keep Git as the real safety net.

---

## Lesson 8: The CLAUDE.md file

* **Core Objective:** Give Claude persistent project knowledge that is loaded at the start of every session.
* **Key Takeaways:**
  * **Contents:** Tech stack, common commands, code style and project conventions, written in Markdown.
  * **Project level:** Stored in the project root and committed so the team shares it.
  * **User level:** Stored in the user configuration folder for personal preferences across projects.
  * **Growth:** Save repeated corrections as rules and point to documents with `@path`, for example `@README.md`.
  * **Setup:** Work without the file at first to see what Claude gets wrong, then run `/init` and keep the result compact.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** Aim for fewer than 200 lines and write rules that can be checked. "Run `pnpm test` before committing" is stronger than "test properly". Private project notes can go in `CLAUDE.local.md`, which should be listed in `.gitignore`.
* **Advanced Concept:** `CLAUDE.md` guides behaviour but does not enforce it. Hard limits belong in permission rules or hooks. An `@` import inside the file also loads that content into context, so splitting a long file this way does not save space.

---

## Lesson 9: Subagents

* **Core Objective:** Delegate side work to separate agents so the main context stays clean.
* **Key Takeaways:**
  * Each **subagent** has an isolated context window and returns a summary.
  * Subagents can run in parallel and suit codebase exploration or web research.
  * They are Markdown files with **YAML frontmatter**. The course creates them through `/agents`.
  * The **description** tells Claude when to use the agent.
  * Options include tool selection, persistent memory and preloaded **skills**, which load in full.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** On versions newer than v2.1.197, `/agents` no longer opens the creation wizard. Ask Claude to create the subagent, or add a file to `.claude/agents/` (project) or `~/.claude/agents/` (personal).

```markdown
---
name: safe-researcher
description: Researches the codebase and reports findings without editing files
tools: Read, Grep, Glob
---
Search the codebase and report relevant file paths, findings and open questions.
```

* **Advanced Concept:** A subagent does not see the conversation history or the files already read by the main session. Important constraints must be included in the delegated task or the agent definition. Without a `tools` or `disallowedTools` setting, it inherits the main session's tools.

---

## Lesson 10: Skills

* **Core Objective:** Package repeated instructions so they load only when they are relevant.
* **Key Takeaways:**
  * A **skill** is built around a `SKILL.md` file and may include scripts and resources.
  * The **description** determines when Claude applies it.
  * **Personal skills** live in `~/.claude/skills`, while **project skills** live in `.claude/skills` inside the repository.
  * Only the name and description load at first, unlike `CLAUDE.md`, which loads in full.
  * An instruction that is explained again and again is a good candidate.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** Write the description around real trigger situations: "Use when reviewing a pull request or checking a diff before commit" works better than "Helps with code".
* **Advanced Concept:** The course contrasts skills with typed slash commands, but custom commands have now been merged into skills, so a skill can also be run as `/name`. For actions with side effects, such as a release or deployment, add `disable-model-invocation: true` so that only the user can start it.

---

## Lesson 11: MCP

* **Core Objective:** Connect Claude Code to external tools and data through the **Model Context Protocol (MCP)**, an open standard.
* **Key Takeaways:**
  * Examples include Linear for issue details and Context7 for current documentation.
  * Add servers with `claude mcp add`. **HTTP** suits remote services and **stdio** runs a local process.
  * **Scopes:** local (one project, one user), user (all projects) and project (`.mcp.json`, shared through version control).
  * `/mcp` shows status and tools, and can reconnect or disable servers.
  * **Context cost:** Tool names and instructions take space. Full definitions load on demand through tool search.
  * A command-line tool such as `gh` or `aws` can use less context than a server.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** The two connection types are added as follows.

```bash
claude mcp add --transport http <name> <url>
claude mcp add <name> -- <command> [args...]
```

* **Advanced Concept:** Connect only trusted servers, because a server that fetches external content can expose a session to **prompt injection**. Keep secrets out of a committed `.mcp.json`. Project servers also need approval, and `claude mcp reset-project-choices` brings the prompt back after it has been dismissed.

---

## Lesson 12: Hooks

* **Core Objective:** Run commands automatically at fixed points so that required actions happen every time.
* **Key Takeaways:**
  * **Hooks** are configured in `settings.json` with an event, an optional tool matcher and a command.
  * **Main events:** `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop` and `Notification`.
  * **Common uses:** formatting, logging, blocking risky operations and sending notifications.
  * **PreToolUse exit codes:** `0` lets the action proceed, `2` blocks it and sends `stderr` to Claude, and other codes show an error without blocking.
  * `/hooks` displays the configuration but does not edit it.
  * Share hooks through `.claude/settings.json` and use `CLAUDE_PROJECT_DIR` for script paths.

### 💡 Tips, Tricks & Advanced Knowledge

* **Pro Tip:** The following hook formats a file after Claude edits or writes it. It requires `jq` and Prettier.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | { read -r f; npx prettier --write \"$f\"; }"
          }
        ]
      }
    ]
  }
}
```

* **Advanced Concept:** `exit 1` does **not** block an action, which is an easy mistake in a safety script. An `Edit|Write` matcher also misses files changed through shell commands, and simple text matching for `rm -rf` can be bypassed by other spellings. Hooks run commands on the machine, so review any hook from a shared repository before trusting it.

---

## QUICK REFERENCE: WHICH FEATURE TO USE

| Need | Feature |
|---|---|
| A fact or convention needed in every session | `CLAUDE.md` |
| A procedure needed only sometimes | Skill |
| Side research that would fill the context | Subagent |
| Access to an external system | MCP or a command-line tool |
| An action that must happen every time | Hook |
| An operation that must be forbidden | Deny rule or `PreToolUse` hook |

## SOURCES

**Course:** [Claude Code 101](https://academy.claude.com/courses/claude-code-101/), all 12 lesson pages

**Documentation used for the advanced notes:**

* [Permissions](https://code.claude.com/docs/en/permissions) and [permission modes](https://code.claude.com/docs/en/permission-modes)
* [Memory](https://code.claude.com/docs/en/memory)
* [Best practices](https://code.claude.com/docs/en/best-practices)
* [Subagents](https://code.claude.com/docs/en/sub-agents)
* [Skills](https://code.claude.com/docs/en/skills)
* [MCP](https://code.claude.com/docs/en/mcp)
* [Hooks](https://code.claude.com/docs/en/hooks-guide)
* [Checkpointing](https://code.claude.com/docs/en/checkpointing) and [local code review](https://code.claude.com/docs/en/code-review-local)
* [Error reference](https://code.claude.com/docs/en/errors)
