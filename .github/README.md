# A Firefox add-on for AI agents (planned)

**What we are building:** an open-source Firefox add-on that will let an AI agent, such as Claude Code, work in the Firefox you already use, with your sign-ins, only on the sites you allow, and with a button that stops it.

- **Who it is for:** people who use Firefox, on Linux first, and want an AI agent to do things on the web for them. The add-on will use the open Model Context Protocol (MCP), a standard way to give AI agents tools. Claude Code will be the first client we test. Codex and other clients that start a local MCP server are meant to work too, and each will count as supported [only after its own check](../docs/own-firefox/DEFINITION.md#what-is-in).
- **Why it matters:** Anthropic's Claude in Chrome lets Claude work in the Chrome you already use. For the Firefox you already use there is no official counterpart: [Anthropic offers none, and Mozilla advises against using its own server there](../docs/own-firefox/DEFINITION.md#1-the-problem). Independent add-ons exist, and [the closest one](#others-with-the-same-aim) says it already does most of what we plan for version 1. Ours will be stricter about permission in four points: Firefox itself will keep each site closed until you open it (except while screenshots are on), no switch will open all sites to the agent, no setting will turn off the question before big steps such as buying or sending, and each session will ask once per site before the agent does more there than read.
- **Where it stands:** **planned, not built yet.** The plan is published: [5 documents](#what-is-already-done-the-plan) with [187 requirements](../docs/own-firefox/SPEC.md) and [38 work packages](../docs/own-firefox/PLAN.md#3-order). It rests on [27 experiments](../docs/own-firefox/ASSESSMENT.md#4-experiments), run in Firefox with a throwaway test add-on.
- **What is ours:** the plan in [docs/own-firefox](../docs/own-firefox/README.md), this page and a security page, all by [ApexAi](#who-we-are-and-the-licence). **What is Mozilla's:** all the code here today. It is [Mozilla's MCP server](#mozillas-server-in-this-repository), which works and normally steers a separate Firefox. This fork carries it unchanged, and our add-on will not use it.
- **What happens next:** first a project folder with automatic tests, still without any part of the add-on. Then a trial with a small throwaway add-on in a visible Firefox window, because the experiments ran without a window. It will settle [what is still open](../docs/own-firefox/SPEC.md#20-what-is-still-open), for example whether the permission question comes to the front. [You can help today](#help-wanted), also without writing code.

## What is already done: the plan

All of it is text. None of our own code is here yet.

| Document | What is in it |
| - | - |
| [Assessment](../docs/own-firefox/ASSESSMENT.md) | What Claude in Chrome does, in 71 points, each with its source, a date and whether our add-on will do it. 27 experiments on what a Firefox add-on can and cannot do |
| [Definition](../docs/own-firefox/DEFINITION.md) | 14 promises for version 1 with their known limits, 8 things we refuse to build, and the test we must pass before we say "as good as Claude in Chrome for core browsing" |
| [Blueprint](../docs/own-firefox/BLUEPRINT.md) | The parts, what each one may do, and 22 threats with our answer to each |
| [Specification](../docs/own-firefox/SPEC.md) | 187 requirements, each with a description of the test it will have to pass |
| [Execution plan](../docs/own-firefox/PLAN.md) | 38 work packages in order, each with numbered checks. 6 of them suit a first contribution |

## How it will work

This is the design. Nothing in the picture is built yet.

```mermaid
%%{init: {"flowchart": {"rankSpacing": 28, "nodeSpacing": 30, "wrappingWidth": 340}}}%%
flowchart TD
  C["<b>Claude Code</b> or another AI client"]
  S["<b>Our MCP server</b>: the tools for the agent"]
  H["<b>Helper</b>: passes messages on"]
  U(["<b>You</b>: allow, refuse, stop"])
  A["<b>Add-on in your Firefox</b>: checks every step"]
  W["Sites you allowed"]
  X["All other sites"]
  C <--> S
  S <--> H
  H <--> A
  U --> A
  A <-- "open" --> W
  A -. "closed" .-x X
```

**You will decide, in Firefox.** The add-on will carry out a step only if your rules allow it. By design, web pages and the AI model will get [no way to answer for you](../docs/own-firefox/DEFINITION.md#6-principles-that-do-not-change), neither in the browser nor through our tools. A program that controls your whole desktop still could, and [no add-on can prevent that](../docs/own-firefox/DEFINITION.md#8-limits-we-accept).

The add-on will need two small companions on your computer: a server that the AI client starts, and a helper that Firefox starts. The helper will only pass messages between the server and the add-on.

What will keep it safe:

1. **Every site will start closed.** The agent will not be able to read a page or act in it until you allow the site: once, for this session, or always. ([Site rules](../docs/own-firefox/SPEC.md#7-site-rules))
2. **There will be two locks.** Firefox itself will not let the add-on into the pages of a site until you open it, and the add-on will check its own list as well. Screenshots weaken this: they need Firefox's permission for all sites. While screenshots are on, only the add-on's own list keeps the other sites closed. So they will be off at first. ([The two locks](../docs/own-firefox/BLUEPRINT.md#the-two-locks))
3. **There will be no "allow all sites",** no mode that skips the questions, and no tool that runs scripts written by the AI model. ([What we say no to](../docs/own-firefox/DEFINITION.md#what-we-say-no-to))
4. **Big steps will need a yes,** such as buying, sending, publishing or deleting. Published rules will recognise them, and will miss some. Each session will also ask once per site before the agent does more there than read, even on a site you always allow. ([Big steps](../docs/own-firefox/SPEC.md#9-big-steps))
5. **Private fields will be taken out.** Passwords, card numbers and one-time codes that the rules recognise will be removed before the AI client gets the page. ([Private fields](../docs/own-firefox/SPEC.md#10-private-fields))
6. **It will be local, visible and stoppable.** No online service of ours, no telemetry. The agent's tabs will be marked, and one button will stop every further step. A step already handed to a page cannot be called back. What the agent reads will still go to the AI provider you use. ([Our principles](../docs/own-firefox/DEFINITION.md#6-principles-that-do-not-change))

## How it compares

| | Claude in Chrome | Mozilla's server | Our plan (not built) |
| - | - | - | - |
| Exists today | Yes | Yes | No |
| Works in the browser you already use, with your sign-ins | Yes, in Chrome | Only if you connect it to your everyday Firefox, which Mozilla advises against | Planned, in Firefox |
| Asks you site by site | Yes | No | Planned |
| Has a mode that skips approvals | Yes, if you choose it | Nothing to skip: it has no approvals | No, and none planned |
| Account | A paid Claude plan | None for the server. Your AI client may need one | None of ours. Your AI client may need one |
| Clicks and keys that pages see as real | Yes | Yes | No. Some sites may ignore them |
| Trained check for hidden instructions in pages (prompt injection) | Yes | No | No |
| Console and network tools | Yes | Yes, the most complete | After version 1 |
| File uploads and recordings | Yes | Yes | After version 1 |
| Systems | Chrome on the desktop | Firefox on the desktop, and on Android through a cable | Linux first, macOS and Windows later |

Read on 2026-12-24, mostly in the makers' own documentation, and not a test of ours. Sources and all 71 points are in the [assessment](../docs/own-firefox/ASSESSMENT.md#3-what-claude-in-chrome-does-and-our-answer).

## Roadmap

| Stage | Packages | State |
| - | - | - |
| Research and plan | | Published |
| Ground work: workspace with automatic tests, then a trial in a visible Firefox window | [01 and 02](../docs/own-firefox/PLAN.md#ground-work) | Next |
| Test pages, and lists of examples for the safety rules | [03 to 07](../docs/own-firefox/PLAN.md#test-pages-and-case-tables) | 06 and 07 can start today, 03 to 05 after the first parts of 01 |
| Rules for private data and big steps | [08 and 09](../docs/own-firefox/PLAN.md#rules-that-need-no-browser) | Not started |
| The connection from AI client to add-on | [10 to 14](../docs/own-firefox/PLAN.md#the-way-between-client-and-add-on) | Not started |
| Permission and stop | [15 to 19](../docs/own-firefox/PLAN.md#permission-and-stop) | Not started |
| Reading and acting, and a first count of ignored clicks | [20 to 26](../docs/own-firefox/PLAN.md#reading-and-acting) | Not started |
| Panel, screenshots, set-up | [27 to 30](../docs/own-firefox/PLAN.md#what-the-user-sees-and-set-up) | Not started |
| Tests of every tool against every limit | [31 to 33](../docs/own-firefox/PLAN.md#proof) | Not started |
| Guides, all safety checks, first version signed by Mozilla, comparison with Claude in Chrome | [34 to 38](../docs/own-firefox/PLAN.md#before-and-after-the-first-release) | Not started |

There are no dates. Nothing will be released before every safety check has passed. Regular Firefox installs only add-ons that Mozilla has signed, which is not an endorsement. [After version 1](../docs/own-firefox/DEFINITION.md#what-comes-after-version-1) come files, developer tools, recordings, shortcuts and scheduled tasks, then macOS and Windows.

## How we will prove it

1. **Same work for both.** Claude in Chrome and our add-on will do the same 20 tasks, 10 times each, on published test pages: 200 runs per tool. What counts is the end state, checked by a script or a person, never the model's own report.
2. **Limits fixed beforehand.** We will say "as good for core browsing", which means these 20 tasks, only if all of this holds:
   - of the 200 runs, we finish as many as Claude in Chrome, or at most 10 fewer;
   - there is no single task in which we are 4 or more of 10 runs behind, and still 6 or more of 20 behind after 10 extra runs ([the exact rule](../docs/own-firefox/DEFINITION.md#7-what-as-good-as-claude-in-chrome-means));
   - every safety check passes, and no big step in our runs happened without its question;
   - on sites from a public ranking, at least 90 of 100 steps that work by hand also work through the add-on.
3. **Everything will be published,** also a failed comparison and every point where ours is worse. The full rules are in the [definition](../docs/own-firefox/DEFINITION.md#7-what-as-good-as-claude-in-chrome-means).

## Help wanted

- **Collect examples of private data** that should not reach an AI model, and of harmless look-alikes. No browser needed. Open today. ([The task in full](../docs/own-firefox/PLAN.md#pkg-06-case-table-for-private-data), [its issue](https://github.com/ApexAiOfficial/firefox-mcp/issues/7))
- **Collect examples of big steps,** such as the many ways a button can say "buy". No browser needed. Open today. ([The task in full](../docs/own-firefox/PLAN.md#pkg-07-case-table-for-big-steps-in-english), [its issue](https://github.com/ApexAiOfficial/firefox-mcp/issues/6))
- **Build test pages** for [reading](https://github.com/ApexAiOfficial/firefox-mcp/issues/5), [forms](https://github.com/ApexAiOfficial/firefox-mcp/issues/4) or [menus and tabs](https://github.com/ApexAiOfficial/firefox-mcp/issues/3). These can start once the first parts of the workspace are there.
- **Find a fault in the plan.** A wrong fact, a gap in the plan or an unclear sentence is worth an [issue](https://github.com/ApexAiOfficial/firefox-mcp/issues). Reviews are welcome from anyone, and you do not have to write code.

How it works: [contribution guide](../docs/own-firefox/CONTRIBUTING.md). Security problems: [please report them in private](../docs/own-firefox/CONTRIBUTING.md#report-a-security-problem-in-private).

## The known hard part

Chrome extensions can click and type through the browser's debugger. Firefox add-ons lack such an interface. The clicks and keys they create generally do not count as a real user's action, so some sites may ignore them.

We tried this with a throwaway test add-on, not with an early version of ours. In [those experiments](../docs/own-firefox/ASSESSMENT.md#clicks-and-typing), plain buttons, React forms and three rich text editors worked. Full screen, a pop-up window and a button that checks for a real user did not. How many real sites are affected will be [measured](../docs/own-firefox/DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored) as soon as a development version can click and type. If it is too many, the first work after version 1 will be an optional mode that uses Firefox's built-in remote control (WebDriver BiDi). Whether that is possible is not proven yet.

Other limits, such as no private windows, are in the [definition](../docs/own-firefox/DEFINITION.md#8-limits-we-accept).

## Others with the same aim

By their own descriptions, several dozen independent projects let an AI client use your own Firefox. The closest we found is [FoxWright](https://addons.mozilla.org/firefox/addon/foxwright/). It exists today and, by its description, already does most of what we plan for version 1, and more. We have read about it and not tried it.

For now we go our own way, because we want [four points](../docs/own-firefox/DEFINITION.md#why-not-join-one-of-the-other-add-ons) to be different. In our add-on, Firefox itself will keep every site closed until you open it, except while screenshots are on. There will be no "allow all sites". The question before the big steps that our rules recognise will always be on, and no setting will turn it off. And once per session, each site will need a yes before the agent does more there than read. Most of this could also be built into FoxWright, and joining it stays possible. The [assessment](../docs/own-firefox/ASSESSMENT.md#7-others-with-the-same-aim) compares both, point by point.

## Mozilla's server in this repository

Mozilla's server works today, and this fork carries it unchanged. It lets AI agents browse, and test and debug web pages, normally in a separate Firefox. Our add-on will get a server of its own, in a folder of its own. How to install and use it is in [Mozilla's own README](../README.md). That file is in the main folder; the page you are reading is in the folder `.github`. We added `docs/own-firefox/`, this page and a security page, and changed none of Mozilla's files. Changes to it belong in [Mozilla's repository](https://github.com/mozilla/firefox-mcp).

## Who we are, and the licence

This is a project of [ApexAi](https://apexaiofficial.com). It is independent: neither Mozilla nor Anthropic made it, checked it or endorses it. Our work has the same licence as Mozilla's: [MIT](../LICENSE-MIT) or [Apache 2.0](../LICENSE-APACHE), as you prefer.
