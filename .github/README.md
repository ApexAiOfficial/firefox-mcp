# A Firefox add-on for AI agents (planned)

**[Planned, not built yet.](#roadmap)** An open-source add-on for Firefox users, Linux first, meant to let Claude Code, Codex and other AI agents read, click and type in the Firefox you already use, with your sign-ins and a stop button, only on sites you allow. Claude Code comes first; others count as supported only after our tests.

- **[Why:](#how-it-compares)** Claude in Chrome does this for Chrome. In your everyday Firefox, only independent add-ons offer that, not Anthropic or Mozilla.
- **[The closest:](#others-with-the-same-aim)** FoxWright, by its description, does most of this. We want stricter permissions.
- **[Our aim:](#how-it-will-work)** every site starts closed. Big steps our rules recognise, such as buying or deleting, ask first.
- **[Today:](#what-exists-today)** our plan (187 requirements, 29 finished experiments). The code is Mozilla's MCP server, unchanged. That server works, normally in a separate Firefox.
- **[Next:](#roadmap)** a code folder with tests, then a trial in a visible Firefox. [You can help](#help-wanted) without code.

## What exists today

**The plan is ours:** five documents, with this page and a security page.

| Document | What is in it |
| - | - |
| [Assessment](../docs/own-firefox/ASSESSMENT.md) | What Claude in Chrome does, in 71 points with sources and our answers. 29 experiments on what a Firefox add-on can do |
| [Definition](../docs/own-firefox/DEFINITION.md) | 14 promises for version 1 with their known limits, 8 things we refuse to build, and how we will test our claims |
| [Blueprint](../docs/own-firefox/BLUEPRINT.md) | The parts, what each may do, and 22 threats with our answers |
| [Specification](../docs/own-firefox/SPEC.md) | 187 requirements, each with the test it will have to pass |
| [Execution plan](../docs/own-firefox/PLAN.md) | 38 work packages in order. 6 of them suit a first contribution |

The [experiments](../docs/own-firefox/ASSESSMENT.md#4-experiments) ran without a visible window, on small local test pages. Their throwaway code is not published, so each entry says enough to repeat it.

**All the code is Mozilla's.** Its MCP server lets AI agents browse, test and debug web pages, normally in a separate Firefox. [Mozilla's own README](../README.md) says how to use it, and changes belong in [Mozilla's repository](https://github.com/mozilla/firefox-mcp). Our add-on will not use it and gets a server of its own.

## How it will work

This is the design:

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

The server and the helper are two small programs on your computer. The AI client starts the first (through MCP, the open Model Context Protocol), and Firefox the second.

1. **Firefox itself will keep each site closed until you open it:** once, for this session, or always. The add-on will check its own list as well. Screenshots need Firefox's permission for all sites, so while they are on, only that list protects the others. They will be off at first. ([The two locks](../docs/own-firefox/BLUEPRINT.md#the-two-locks))
2. **There will be no "allow all sites",** no mode that skips the questions, and no tool that runs scripts written by the AI model. ([What we say no to](../docs/own-firefox/DEFINITION.md#what-we-say-no-to))
3. **Big steps that our rules recognise will always ask,** such as buying, sending, publishing or deleting. The rules will be published, and they will miss some. ([Big steps](../docs/own-firefox/SPEC.md#9-big-steps))
4. **A site that you always allow will still ask in each new session** before the agent first clicks, types or scrolls there, because every step can hand something over. If the agent has read another site since, it will ask again before the agent enters text of its own there or opens an address that no page offered. Reading, opening the start page, going back or forward, loading again, and showing or closing a tab will not ask. ([Site rules](../docs/own-firefox/SPEC.md#7-site-rules))
5. **Private fields will be taken out.** Passwords, card numbers and one-time codes that our rules recognise will not reach the AI client. ([Private fields](../docs/own-firefox/SPEC.md#10-private-fields))
6. **It will be local, visible and stoppable.** No online service of ours, no telemetry, marked tabs, and one button that stops every further step. A step already handed to a page cannot be called back. What the agent reads still goes to the AI provider you use. ([Our principles](../docs/own-firefox/DEFINITION.md#6-principles-that-do-not-change))

By design, neither a web page nor the AI model can answer these questions for you, and [the release tests must show it](../docs/own-firefox/DEFINITION.md#claim-1-version-1-works). A program that controls your whole desktop [still could](../docs/own-firefox/DEFINITION.md#8-limits-we-accept).

## The known hard part

Chrome extensions can click and type through the browser's debugger. Firefox add-ons lack such an interface. Their clicks and keys generally do not count as a real user's action, so some sites may ignore them. In [our experiments](../docs/own-firefox/ASSESSMENT.md#clicks-and-typing), plain buttons, React forms and three rich text editors worked. Full screen, a pop-up window and a button that checks for a real user did not. We will [count it on real sites](../docs/own-firefox/DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored) as soon as a development version can click. If too many ignore them, an optional mode with Firefox's built-in remote control becomes the first work after version 1. Whether it can work is not proven.

## How it compares

| | Claude in Chrome | Mozilla's server | FoxWright (by its own description, not tried by us) | Our plan (not built) |
| - | - | - | - | - |
| Exists today | Yes | Yes | Yes | No |
| Works in the browser you already use, with your sign-ins | Yes, in Chrome | Only if you connect it to your everyday Firefox, which Mozilla advises against | Yes, in Firefox | Planned, in Firefox |
| Asks you site by site | Yes | No | Yes | Planned |
| Can skip those questions | Yes, if you choose that mode | Nothing to skip: it has no approvals | Yes, if you choose "Allow all sites" | No, and none planned |
| Buying | Prohibited by its rules | No rule | Allowed. A question before it can be turned on; it is off at first | Only after your yes, where our rules recognise it |
| Hides passwords, card numbers and codes that it recognises | Yes, and identity numbers | No | Yes. Identity numbers are not named | Planned, without identity numbers |
| Trained check for hidden instructions in pages (prompt injection) | Yes | No | None named | No |
| Clicks and keys that pages see as real | Yes | Yes | Only when Firefox is started with remote control | No. Some sites may ignore them |
| Console and network tools | Yes | Yes, the most complete | Yes | After version 1 |
| File uploads and recordings | Yes | Yes | Yes | After version 1 |
| Account, besides the one your AI client may need | A paid Claude plan | None | None named | None |
| Systems | Chrome on the desktop. With Claude Code also other Chromium browsers | Firefox on the desktop, and on Android through a cable | Firefox on Linux, macOS and Windows | Linux first, macOS right after version 1, Windows later |

Read on 2026-12-24, mostly in the makers' own documentation, and not tested by us. The sources are in the [assessment](../docs/own-firefox/ASSESSMENT.md#3-what-claude-in-chrome-does-and-our-answer).

**How we will test the comparison.** Claude in Chrome and our add-on will do the same 20 tasks, 10 times each. We will say "as good for core browsing" only after nearly as many finished runs, no task that we clearly fail, every safety check passed, and, on 50 to 100 public sites, at least 90% of the steps that work by hand working through the add-on too ([the exact rule](../docs/own-firefox/DEFINITION.md#claim-2-as-good-as-claude-in-chrome-for-core-browsing)). Every result will be published.

## Others with the same aim

By their own descriptions, several dozen independent projects let an AI client use your own Firefox. The closest we found is [FoxWright](https://addons.mozilla.org/firefox/addon/foxwright/). By its own description it already does most of what we plan for version 1, and more. We have not tried it. For now we go our own way because of [the first four points](#how-it-will-work) above, which are aims and not tested yet. Most of them could also be built into FoxWright, and [joining it stays possible](../docs/own-firefox/DEFINITION.md#why-not-join-one-of-the-other-add-ons). The [assessment](../docs/own-firefox/ASSESSMENT.md#7-others-with-the-same-aim) compares both.

Mozilla has an assistant of its own inside Firefox, [Smart Window](https://www.firefox.com/en-US/blog/firefox-smart-window/). It is in beta and brings its own conversation, and we found no way to connect an outside agent to it.

## Roadmap

| Stage | State |
| - | - |
| Research and plan | Published |
| A code folder with automatic tests, then a trial with a throwaway add-on in a visible Firefox window. It will settle part of [what is still open](../docs/own-firefox/SPEC.md#20-what-is-still-open) | Next |
| Test pages, and lists of examples for the safety rules | [Open for help](#help-wanted) |
| Building: rules, connection, permission and stop, reading and acting, set-up | Not started |
| Proof: every tool against every limit, all safety checks, the first version signed by Mozilla, the comparison | Not started |

The [execution plan](../docs/own-firefox/PLAN.md#3-order) has all packages in order. There are no dates, and nothing will be released before every safety check has passed. Mozilla's signature, which regular Firefox asks for, is not an endorsement. [After version 1](../docs/own-firefox/DEFINITION.md#what-comes-after-version-1) comes macOS, then files, developer tools, recordings, shortcuts and scheduled tasks, and later Windows.

## Help wanted

- **Collect examples of private data** and of harmless look-alikes. No code needed. ([Issue 7](https://github.com/ApexAiOfficial/firefox-mcp/issues/7))
- **Collect examples of big steps,** such as the many ways a button can say "buy". No code needed. ([Issue 6](https://github.com/ApexAiOfficial/firefox-mcp/issues/6))
- **Build test pages** for [reading](https://github.com/ApexAiOfficial/firefox-mcp/issues/5), [forms](https://github.com/ApexAiOfficial/firefox-mcp/issues/4) or [menus and tabs](https://github.com/ApexAiOfficial/firefox-mcp/issues/3), once the first parts of the code folder are there.
- **Find a fault in the plan.** A wrong fact, a gap or an unclear sentence is worth an [issue](https://github.com/ApexAiOfficial/firefox-mcp/issues).

How it works: [contribution guide](../docs/own-firefox/CONTRIBUTING.md). Security problems: [please report them in private](../docs/own-firefox/CONTRIBUTING.md#report-a-security-problem-in-private).

## Who we are, and the licence

This is a project of [ApexAi](https://apexaiofficial.com). It has one maintainer today. It is independent: Mozilla, Anthropic and OpenAI have no part in our add-on and do not endorse it. Our work has the same licence as Mozilla's: [MIT](../LICENSE-MIT) or [Apache 2.0](../LICENSE-APACHE), as you prefer.
