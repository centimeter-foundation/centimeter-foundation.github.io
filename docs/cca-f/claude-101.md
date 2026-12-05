# CLAUDE 101: DETAILED LESSON NOTES

[Claude 101](https://academy.claude.com/courses/claude-101) is a Claude Academy course on using Claude for everyday work. It has 13 lessons, takes about 2.5 hours and ends with a quiz and a completion badge. A Claude account on any plan is enough to start, and no earlier experience with AI is expected.

**How to read these notes:** the main text of each lesson reports what the course teaches. The **Advanced tips** block at the end goes beyond the course and is based on Anthropic documentation, linked under each block. Plan limits and menus change often, so they are best confirmed on those pages.

## CONTENTS

- Meet Claude: lessons 1 to 4
- Organizing your work and knowledge: lessons 5 to 7
- Expanding Claude's reach: lessons 8 to 10
- Putting it all together: lessons 11 and 12
- Conclusion: lesson 13

## MEET CLAUDE

### Lesson 1: [What is Claude?](https://academy.claude.com/courses/claude-101/what-is-claude)

The lesson presents Claude as a thinking partner rather than a question-and-answer chatbot. Its design follows Constitutional AI, an approach meant to reduce harmful or discriminatory output, align the model with human values and keep its behavior transparent. Claude is also steerable, which means that tone, personality and behavior respond to direction.

Five groups of abilities are described:

- **Writing:** social media posts, emails and long reports, revised for tone and structure.
- **Research and analysis:** exploring a question from several angles and reading uploaded documents.
- **Coding:** writing, debugging and explaining code in many languages.
- **Reasoning:** math, strategy and analysis, with a Thinking feature for step-by-step work.
- **Learning:** adjusting to a learner's pace, or guiding the reasoning without handing over the answer.

The context window is given as more than 200K tokens (about 500 pages), with up to 1M tokens on paid plans for supported models. The main entry point is Claude.ai together with its desktop and mobile apps, where conversations, projects, memory and preferences stay in sync. Claude Code, Claude Tag, Claude Design and Claude for Microsoft 365 are introduced briefly here. As a reflection exercise, learners are asked to look for work tasks, for instance in a calendar, where a thinking partner would help.

#### Advanced tips

- Usage limits and the context window are different things. The first controls how much work can be done over a period, while the second controls how much one conversation can hold.
- Paid plans generally have a session limit that resets every five hours as well as a weekly limit. Length of the conversation, attachments, tools, model and effort level all affect how fast they are used.
- On paid plans with code execution enabled, earlier messages are summarized automatically when a long chat approaches the context limit. Important decisions are still worth restating.

Sources: [usage and length limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), [context window on paid plans](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans)

### Lesson 2: [Your first conversation with Claude](https://academy.claude.com/courses/claude-101/your-first-conversation-with-claude)

Claude brings the AI capability, and the user brings context and expertise. Requests can therefore be written as they would be to a coworker, in natural and concise language. The sidebar keeps past chats, Projects and Artifacts within reach.

A prompt is built in three parts:

1. **Setting the stage:** role, objective and background.
2. **Defining the task:** the action wanted and its details.
3. **Specifying rules:** style, tone, format and any examples.

The sample prompt asks for research behind an investor pitch deck for an independent streaming startup. It requests current web sources with citations and a report of up to five pages covering a summary, the market, competitors and growth opportunities.

Uploads can be PDF, DOCX, CSV, TXT, PNG or JPEG files, and Claude reads charts and other visuals as well as text. Web search and connected sources such as Google Drive can supply further context. Claude Sonnet is the recommended default, whereas Claude Opus suits demanding work such as multi-step financial analysis. Extended thinking helps with complex problems but adds waiting time.

A first reply can be improved by asking follow-up questions, stating what did and did not work, or editing an earlier message with the pencil icon. Memory keeps useful context such as role and preferences, while Instructions in Settings apply to every conversation. An update note from December 2025 says that most tool options now sit under the **+** button and that newer models use an **Effort** setting instead of a thinking switch.

#### Advanced tips

- Memory can be reviewed and corrected under **Settings > Your Claude**. Claude can also be told in a chat to remember, change or forget something.
- For one conversation that should neither use nor update memory, switch Memory off in the **+** menu before the first message. An incognito chat goes further and is not saved to chat history.
- Paid plans can search past chats, so a request such as "find the earlier discussion about the budget" saves explaining it again.
- Resetting memory deletes everything, project memories included, and cannot be undone. Pausing is the safer choice.

Sources: [chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [incognito chats](https://support.claude.com/en/articles/12260368-use-incognito-chats)

### Lesson 3: [Getting better results](https://academy.claude.com/courses/claude-101/getting-better-results)

Most disappointing output can be traced to something missing from the request.

| Problem | Suggested fix |
| --- | --- |
| Generic response | Add the audience, role and constraints |
| Wrong length | State a number of paragraphs or a word limit |
| Wrong format | Show an example or describe the structure |
| Plausible but incorrect information | Check key facts, ask for sources or confidence levels, use web search |
| Wrong tone | Describe the tone or provide a writing sample |

The first prompt should be treated as the opening of a conversation. Useful parts of a draft are kept, the rest is refined with specific feedback, and a fresh chat is often quicker once the discussion has drifted.

AI Fluency means the judgment needed to work well with AI. Its 4D Framework, from Professors Rick Dakan and Joseph Feller, has four parts:

- **Delegation:** deciding what belongs to a person and what to AI.
- **Description:** stating the task, output and desired behavior clearly.
- **Discernment:** judging quality, accuracy and suitability.
- **Diligence:** using AI responsibly and openly, and answering for the result.

The lesson also teaches simple evaluations. Collect 5 to 10 examples of a regular task, write test prompts with the usual context, compare the outputs with the examples and then adjust. In the sample case, Rio, a program director at Valley Veterans Services, tests quarterly attendance and employment analysis on data whose results are already known. Some gaps close once program type is mentioned, but cohort analysis turns out to need enrollment dates. A task that still cannot reproduce known results after several refinements should not be delegated. For spreadsheet formulas or data cleaning, asking Claude to explain its steps makes checking easier.

#### Advanced tips

- Separate instructions, background, examples and data with descriptive XML tags such as `<instructions>` or `<example>`. This lowers the chance of one being read as another.
- Give several examples that differ from one another, including awkward cases, so that Claude does not copy an accidental pattern.
- State the reason behind a rule. "This text will be read aloud, so avoid ellipses" works better than a bare ban.
- With long documents, place the material first and the question last. The developer documentation reports quality gains of up to 30% in tests, mainly with several complex documents.
- Ask Claude to pull out the relevant quotes before answering a question about a long document.

Source: [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

### Lesson 4: [How you'll work with Claude on your desktop](https://academy.claude.com/courses/claude-101/claude-desktop-app-chat-cowork-code)

The lesson sorts work into three shapes and asks learners to recognize the shape before picking a tab.

| Shape of work | Place | Best suited to |
| --- | --- | --- |
| Turn-by-turn collaboration | Chat | Brainstorming, drafting, editing, quick questions |
| Handing off a whole task | Cowork | Multi-step work, finished files, recurring jobs |
| Building software | Code tab | Reading, writing, testing and running code |

On a Mac, Chat adds a compact window opened by double-tapping Option, along with screenshots, window sharing and dictation. Cowork can read and save files in a chosen folder, run scheduled jobs, split large work among subagents and gather web data through Claude in Chrome. Plugins bundle skills, connectors and agents for particular roles. Computer use, a research preview on Pro and Max, asks permission for each application. Tasks that need local files run only while the app is open.

Handing off still leaves room for control, since Claude can show its plan, ask questions and wait for approval before actions such as sending an email. The Code tab offers visual diffs, a terminal and git tracking. It runs either on a local folder or in the cloud on a GitHub repository. Cowork and the Code tab need a paid plan.

> **Update since the course:** Anthropic's help center now says that chat and Cowork are being merged into one conversation, in stages. Some accounts will therefore no longer see two separate options.

#### Advanced tips

- A good hand-off names the outcome, the output format and the inputs, such as files, links or apps.
- Choose how closely Claude is supervised. Manual approval asks before actions, automatic approval screens them itself, and skipping approvals should be reserved for fully trusted work.
- Connect only the folders a task needs, and keep sensitive material such as financial records out of them.
- Web pages and outside documents can carry hidden instructions (prompt injection). Stop a task that starts behaving unexpectedly.
- Check the output of scheduled tasks regularly instead of assuming that each run succeeded.

Sources: [chat and Cowork are one Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude), [using Cowork safely](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely)

## ORGANIZING YOUR WORK AND KNOWLEDGE

### Lesson 5: [Introduction to projects](https://academy.claude.com/courses/claude-101/introduction-to-projects)

A project is a self-contained workspace for ongoing work, with its own chat history, instructions and knowledge base. It is set up in three steps.

1. **Create it.** Add a name, a short description and the visibility setting. The description is for people only, because Claude does not see it.
2. **Write instructions.** Cover the context, process, tone and requirements. Instructions can also trigger a routine, for example summarizing every uploaded transcript in a fixed structure.
3. **Add knowledge.** Upload files such as brand guidelines, templates, research or meeting notes, or connect Google Drive.

Supported formats include PDF, DOCX, CSV, TXT and HTML. When the collection nears the context limit, retrieval-augmented generation (RAG) searches it and loads only the relevant parts, which is said to expand capacity by up to ten times. Information from one chat does not reach another unless it is added to the knowledge base, and a file attached inside a chat stays there.

Team and Enterprise members can share a project by name, email or with the whole organization. The levels are Can view, Can edit and Owner. Good habits include starting with one narrow purpose, replacing outdated files, using descriptive file names and naming the document in a question. Suggested uses range from product launches and client accounts to course design and home renovation.

#### Advanced tips

- Keep reusable documents in project knowledge. Reused project content is cached and counts less against usage limits, although the cache expires after a period of inactivity.
- Keep instructions short and general. Details that matter for only one task belong in that chat.
- Each project has its own memory. It can also draw on memory from chats outside projects, which can be stopped by turning off **Use account memory** on the project page.

Sources: [usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices), [usage and length limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), [chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)

### Lesson 6: [Creating with artifacts](https://academy.claude.com/courses/claude-101/creating-with-artifacts)

An artifact is a standalone output shown beside the conversation, made to be edited and used again.

- **Claude Design:** landing pages, mockups and prototypes, edited on a canvas with an optional design system.
- **Claude Slides:** presentations built from notes or reports, with export to PowerPoint or PDF.
- **Claude Docs:** shared rich-text documents with comments and export to Word or Google Docs. Charts taken from connected tools are snapshots and must be refreshed on request.
- **Other artifacts:** dashboards, trackers, flowcharts, interactive pages and code.

File creation is a separate feature that produces downloadable Office or PDF files, whereas an artifact opens in Claude and is shared by link. Changes can be made directly, through comments or by asking in the conversation, although direct editing and commenting need the web or desktop app.

Artifacts are private at first, and recipients need a Claude account to be given access by name. Pro and Max users can share by link and publish designs or decks publicly. Team and Enterprise links stay inside the organization unless external sharing is enabled, and Free users can copy, download or publish. The lesson advises naming the deliverable, describing the end user and building the artifact after Claude understands the problem.

> **Update since the course:** the course describes Design, Slides and Docs as beta features on paid plans, while the current help center lists these templates on all plans.

#### Advanced tips

- Some artifacts can store data. Personal storage is private to each user, but shared storage is visible to everyone using the artifact, so check which applies before entering anything sensitive.
- On paid plans, an artifact can read from and write to connected apps on the web and desktop. Each person normally connects an individual account.
- An artifact can call Claude from inside itself, which turns it into a small AI application without an API key. Each user's activity counts against that user's own limits.

Source: [what artifacts are and how to use them](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)

### Lesson 7: [Working with skills](https://academy.claude.com/courses/claude-101/working-with-skills)

Skills are folders of instructions, scripts and resources that Claude loads when a task calls for them. Anthropic Skills mainly create Excel, Word, PowerPoint and PDF files. Custom Skills hold the workflows of a user or organization, such as variance analysis, a brand voice review or a compliance checklist.

They are available on all plans but require code execution and file creation. The setting is under **Settings > Capabilities**, and individual skills are switched on under **Customize > Skills**. Team and Enterprise availability also depends on administrators. Claude chooses skills on its own, and its reasoning shows when one is in use. In Chat, editing an uploaded Office or PDF file produces a new version and leaves the original unchanged.

To build a custom skill, describe the workflow in a chat, answer Claude's questions about good output, attach templates or samples and save the result. Where Projects hold knowledge, a skill defines a process, and the two can be combined. A call preparation skill, for instance, could read customer profiles kept in a project. Skills may contain executable code, so only trusted ones should be installed after review.

#### Advanced tips

- The description decides whether a skill is triggered. It should say both what the skill does and when to use it, in the third person and with likely keywords.
- Keep the main `SKILL.md` file under 500 lines and move long material into separate files linked directly from it.
- Before writing much, run the task without a skill, note the failures and turn at least three of them into test cases.
- Use one chat to draft the skill and a fresh one to test it, then feed the observed problems back.
- If a skill is ignored, confirm that it is switched on, sharpen the description or name the skill in the request.

Sources: [skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [using skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## EXPANDING CLAUDE'S REACH

### Lesson 8: [Connecting your tools](https://academy.claude.com/courses/claude-101/connecting-your-tools)

Connectors let Claude read from outside tools and, with permission, act in them by creating records, updating tasks or drafting content. They rely on the Model Context Protocol (MCP), a common standard that lets many applications connect in one consistent way.

Web connectors link to cloud services. To add one, find it in the [directory](https://claude.ai/directory), click Connect, sign in, approve the permissions and try a simple request. Desktop extensions are installed through **Settings > Extensions** in the desktop app and reach local files, the browser and native applications. A tool without a listing can be added as a custom connector.

| Category | Examples | Typical request |
| --- | --- | --- |
| Project management | Asana, Linear, Jira | Check tasks that are due |
| Communication | Slack, Gmail | Recall a decision from a thread |
| Documentation | Notion, Google Drive, Confluence | Find a guideline |
| Business | Stripe, PayPal, HubSpot | Review revenue or deal status |

Claude sees only what the user's own account can see. Individual permissions can be turned off, and the connection can be removed from Claude or from the other service.

#### Advanced tips

- Set each tool to **Always allow**, **Needs approval** or **Blocked**. A sensible start is to allow reading and require approval for anything that sends, changes or deletes.
- Permissions set in Claude can only narrow access. They never grant rights that the source system withholds.
- A custom connector may point to a service that Anthropic has not verified. Check the requested scopes and use "always allow" only for servers trusted to run unsupervised.

Sources: [using connectors](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities), [custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### Lesson 9: [Enterprise search](https://academy.claude.com/courses/claude-101/enterprise-search)

Enterprise Search is a ready-made project, shown in the sidebar as "Ask" followed by the organization's name. It searches company sources, combines the findings and cites them. It is offered on Team and Enterprise plans only.

An Owner completes the setup once. This involves connecting a document tool (Google Drive or SharePoint) and a chat tool (Slack or Microsoft Teams), adding other tools if wanted, then naming and describing the project. Email is recommended but optional. Each member afterwards signs in to the connected services.

Typical questions concern what happened during an absence, current blockers, leave or expense policy, reasons customers choose competitors and whom to ask about a system. Conversations are private, results follow existing access rights, and connected data is not indexed or stored separately.

#### Advanced tips

- Name the sources and give a date range, for example "search Slack and Drive for last month's launch discussions".
- For a thorough answer, search one source at a time and ask for a combined summary at the end.
- Split a broad question when results look incomplete. Searches run live against each tool, so large ones can be slow.
- Start a new conversation after changing the connected tools, because the change does not apply to existing ones.
- Enterprise Search is not available in the mobile apps.

Source: [using enterprise search](https://support.claude.com/en/articles/12489464-use-enterprise-search)

### Lesson 10: [Research for deep dives](https://academy.claude.com/courses/claude-101/research-mode-for-deep-dives)

Research turns one request into an investigation. Claude plans what it needs to know, runs searches that build on one another, follows promising leads and writes an organized report with citations. Sources can include the web and connected tools such as Google Workspace.

It suits detailed reports, competitor or vendor comparisons, market analysis, project planning and briefings that need current facts. Other tools are better in some cases:

- **Web search** for a quick fact.
- **Thinking** for math, debugging or logic that needs no outside information.
- **Enterprise Search** for internal policies and past decisions.

To start, click **+**, select Research and submit the prompt, with web search turned on. A run takes minutes (lesson 2 gives 5 to 45), so the prompt should state the goal, wanted sections and limits such as budget, timeline or location. Claude can help refine it beforehand. A paid plan is required.

#### Advanced tips

- Name the internal source to be used, for instance by asking Claude to pull relevant context from the team's Drive folder.
- Research calls connector tools without asking each time. Disable any connector that should stay out of a particular run.
- Start on the web or desktop when private sources matter. Research on mobile searches only the web and gives no warning about skipping connectors.
- Local MCP servers set up in the desktop app cannot be used by Research.
- A research run can use up limits much faster than a normal chat.

Source: [using Research](https://support.claude.com/en/articles/11088861-use-research-on-claude)

## PUTTING IT ALL TOGETHER

### Lesson 11: [Claude in action: use-cases by role](https://academy.claude.com/courses/claude-101/claude-in-action-use-cases-by-role)

The lesson turns the earlier features into examples for particular jobs. Learners are encouraged to try two or three immediately, using the step-by-step guides in the Use Case Gallery.

| Role | Examples |
| --- | --- |
| General work | Project status reports, user feedback patterns, a brand guideline skill |
| Sales | Battle card library, deal preparation, pipeline reports |
| Marketing | Campaign analysis, adapting content across platforms |
| Finance | Financial models, investment memos, extending an inherited spreadsheet |
| HR | Onboarding guides for new employees |
| Legal | Discovery timelines and pattern analysis |
| Research | Literature review planning, checking statistics against raw data |

#### Advanced tips

- Before large edits to a model or report workbook, work on a trusted copy.
- In an inherited spreadsheet, ask Claude to trace where a figure comes from. Claude for Excel gives cell-level citations that can be clicked and checked.
- For presentations, apply the company template first and request changes to specific slides.

Sources: [Claude for Excel](https://support.claude.com/en/articles/12650343-use-claude-for-excel), [Claude for PowerPoint](https://support.claude.com/en/articles/13521390-use-claude-for-powerpoint)

### Lesson 12: [Other ways to work with Claude](https://academy.claude.com/courses/claude-101/other-ways-to-work-with-claude)

| Product | Where it works | Typical use |
| --- | --- | --- |
| Claude Code | Terminal, IDE, browser, Slack | Building features, debugging, learning a codebase |
| Claude Tag | Slack | Summarizing threads, preparing meetings, onboarding |
| Claude Design | Conversations and claude.ai/design | Prototypes from a brief or sketch, comparing directions |
| Claude for Excel | Sidebar | Explaining formulas, tracing errors, pivot tables and charts |
| Claude for PowerPoint | Sidebar | Drafting decks, speaker notes, consistent formatting |
| Claude for Word | Sidebar | Drafting and revising with tracked changes and comments |
| Claude for Outlook | Sidebar | Sorting mail and drafting replies |
| Claude in Chrome | Browser extension | Summarizing pages, filling forms, multi-step web tasks |

A bug report in Slack can be handed from Claude Tag to a Claude Code session with the thread as context. Claude in Chrome needs a paid plan, asks before high-risk actions and blocks some site categories. It is recommended only for low-risk work on trusted sites.

#### Advanced tips

- **Claude Code:** give it a check that passes or fails, such as tests or a build, and ask for the output as evidence.
- **Claude Code:** keep `CLAUDE.md` short and limited to what cannot be learned from the code, such as team decisions and test commands.
- **Claude Code:** after two failed corrections, run `/clear` and write a better prompt. For an unclear feature, ask to be interviewed, save the specification and build in a new session.
- **Microsoft 365:** the add-ins can work across open files, reading from one application and editing in another.
- **Google Workspace:** an add-on for Docs, Sheets and Slides also exists, although the lesson does not cover it.
- **Chrome:** use a separate browser profile without sensitive accounts, because visible page content can be captured in screenshots.

Sources: [Claude Code best practices](https://code.claude.com/docs/en/best-practices), [work across Microsoft 365 apps](https://support.claude.com/en/articles/13892150-work-across-excel-powerpoint-and-word), [Claude in Google Docs, Sheets and Slides](https://support.claude.com/en/articles/16951679-use-claude-in-google-docs-sheets-and-slides), [using Claude in Chrome safely](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely)

## CONCLUSION

### Lesson 13: [What's next?](https://academy.claude.com/courses/claude-101/what-s-next)

The course closes by suggesting one recurring task from the current week, such as an email, meeting notes or a spreadsheet, to be tried and improved through practice.

Further study includes:

- courses on collaborating with AI and on its capabilities and limitations
- "Claude Code in Action" and "Introduction to Claude Cowork"
- the Use Case Gallery, the Help Center and the Connector Directory
- the prompting documentation on the Claude Platform

#### Advanced tips

As regular use grows, a few habits help the limits last longer:

- plan the request first and group related questions into one message
- send complete material at once, such as the full code snippet or the whole draft
- start a new chat for unrelated work
- check session and weekly use under **Settings > Usage**

Sources: [usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices), [getting started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)

---

*The quiz and completion badge pages are not covered.*
