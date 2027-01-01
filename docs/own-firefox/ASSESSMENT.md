# Assessment

> **Draft for review.** This is a plan. The add-on is not built. Nothing here is a claim about a working product, except the results of the small experiments in [section 4](#4-experiments).

This page answers four questions with evidence:

1. What does Claude in Chrome do today?
2. Which of that can a Firefox add-on do?
3. What does Mozilla's server in this repository already do?
4. What will we do about each point?

The project is independent. It is not a product of Mozilla, Anthropic or OpenAI, and none of them endorses it. "Claude in Chrome" is Anthropic's browser extension. "Mozilla's server" is the MCP server in this repository, which this fork takes from [mozilla/firefox-mcp](https://github.com/mozilla/firefox-mcp).

## 1. The short answer

**A Firefox add-on can cover the core of Claude in Chrome:** reading pages, opening and switching tabs, clicking, typing, filling in forms, scrolling and screenshots, in the user's own Firefox with the user's own sign-ins.

**It cannot match everything.** The main gaps:

- **Real input.** Chrome extensions can use the browser's debugging interface to send input the page sees as real. Firefox has no such interface for add-ons. Our clicks and keys generally do not count as a real user's action, so a page can tell them apart, and some will ignore them ([P-02](#4-experiments)). There is at least one exception: in a plain text field, Firefox marked text that it inserted for us as trusted ([P-04](#4-experiments)).
- **Trained safety checks.** Anthropic screens page content with its own classifiers, and also Claude's actions when it works on its own (CC-53). We have no trained model and will not pretend that fixed rules are the same thing.
- **Account features.** Sessions that follow the user across devices, the chat side panel and the sign-in form all depend on Anthropic's own apps and accounts.

**It can be better in some ways:**

- No ApexAi account, no ApexAi server and no telemetry. The browser and the AI client talk on the same computer only.
- Permission is decided in the add-on. The AI client cannot skip it.
- It can work with MCP clients other than Claude Code, and with Claude Code set-ups that Claude in Chrome does not support, such as an API key.
- A screenshot of a background tab needs no debugging interface ([P-13](#4-experiments)), and areas that belong to sites the user has not allowed can be painted over before the picture leaves the add-on ([P-15](#4-experiments)).
- An open JavaScript dialog did not stop the add-on from reading or closing the tab in our test ([P-11](#4-experiments)).

These are design openings, not results. Whether the finished add-on is as good is decided by the tests in [DEFINITION.md](DEFINITION.md).

## 2. Sources

All pages were read on **2026-12-24**. "Page date" is what the page itself showed that day.

| ID | Page | Page date |
| - | - | - |
| A1 | Anthropic, [Get started with Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) | "Updated yesterday" |
| A2 | Anthropic, [Claude in Chrome permissions guide](https://support.claude.com/en/articles/12902446-claude-in-chrome-permissions-guide) | November 18, 2026 |
| A3 | Anthropic, [Use Claude in Chrome safely](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) | "Updated yesterday" |
| A4 | Anthropic, [Claude in Chrome troubleshooting](https://support.claude.com/en/articles/12902405-claude-in-chrome-troubleshooting) | "Updated yesterday" |
| A5 | Anthropic, [Claude in Chrome admin controls](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls) | "Updated this week" |
| A6 | Anthropic, [Use Claude Code with Chrome](https://code.claude.com/docs/en/chrome) | none shown |
| A7 | The tool list that Claude Code shows for the installed Claude in Chrome extension. An observation, not a documentation page | none |
| A8 | Anthropic, [Set up browser use in Claude Cowork for Team and Enterprise plans](https://support.claude.com/en/articles/16635803-set-up-browser-use-in-claude-cowork-for-team-and-enterprise-plans) | "Updated this week" |
| A9 | Anthropic, [Claude Code changelog](https://code.claude.com/docs/en/changelog) | entry for the version named in the row |
| A10 | Anthropic, [Managed MCP configuration](https://code.claude.com/docs/en/managed-mcp) | none shown |
| A11 | Anthropic, [Claude Code in the desktop app](https://code.claude.com/docs/en/desktop) | none shown |
| A12 | Anthropic, [Use the built-in browser in Claude Cowork](https://support.claude.com/en/articles/16607400-use-the-built-in-browser-in-claude-cowork) | "Updated this week" |
| A13 | Anthropic, [Let Claude use your computer in Cowork](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork) | "Updated over a week ago" |
| F1 | MDN, [Native messaging](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging) | none shown |
| F2 | MDN, [Background scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_scripts) | none shown |
| F3 | MDN, [tabs.captureTab()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/captureTab) | none shown |
| F4 | MDN, [browser compatibility data](https://github.com/mdn/browser-compat-data), version 8.1.14 | 2026-12-17 |
| F5 | Mozilla Extension Workshop, [Add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/) | none shown |
| F6 | Mozilla Extension Workshop, [Firefox's built-in consent for data collection](https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/) | none shown |
| F7 | Mozilla Extension Workshop, [Signing and distribution](https://extensionworkshop.com/documentation/publish/signing-and-distribution-overview/) | none shown |
| F8 | Mozilla Bugzilla, [bug 1891478](https://bugzilla.mozilla.org/show_bug.cgi?id=1891478), document IDs for extensions: fixed in Firefox 153 | 2026-12-23 |
| F9 | MDN, [Content scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_scripts), "Restricted domains" | none shown |
| F10 | MDN, [webRequest.filterResponseData()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/webRequest/filterResponseData) | none shown |
| F11 | Firefox's public source, [release branch](https://github.com/mozilla-firefox/firefox/tree/release), version 162.0.3 that day. The files are named where we use them. We read them and did not run them | 2026-12-24 |
| F12 | Mozilla, [Smart Window](https://www.firefox.com/en-US/blog/firefox-smart-window/) | August 18, 2026, updated December 8, 2026 |
| F13 | MDN, [activeTab permission](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#activetab_permission) | none shown |
| F14 | MDN, [i18n.detectLanguage()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/i18n/detectLanguage) | none shown |
| M1 | This repository, [docs/tools.md](../tools.md) and the root [README.md](../../README.md) | commit `cd3bc80` of Mozilla's repository |

Anthropic's pages do not agree everywhere. We take no position on which one is right. Four differences touch our rows:

- **Other browsers.** A1 says Claude in Chrome is not supported on other Chromium browsers. A6 lists Microsoft Edge, Brave, Arc, Vivaldi and Opera as working with Claude Code.
- **Zero data retention.** A5 says it is not supported for Claude in Chrome. A6 says this only of Claude Code.
- **CAPTCHAs.** A3 describes how the user can let Claude try. A6 says that Claude Code pauses and leaves them to the user.
- **Buying.** A2 lists purchases as prohibited whatever the permissions. A11 says of the browser in the desktop app, which follows "the same safety model", that Claude does not buy without the user's input.

## 3. What Claude in Chrome does, and our answer

How to read the columns:

- **Firefox add-on**: what an add-on can do, whoever writes it. *Full*, *partly* or *no*. "P-" numbers point to our experiments. Where no experiment is named, the verdict rests on Mozilla's documentation or source (F1 to F11) and has not been tried by us.
- **Mozilla's server**: what the server in this repository does today, in a separate or remote-controlled Firefox (M1).
- **Our answer** begins with one of five words. *Version 1* and *later* say when. *No* means that we will not do it. *Different* means that we answer the same need in another way. *Not ours* means that it is the business of the AI client or of someone else. What version 1 leaves out of a row is said there. The scope itself is defined in [DEFINITION.md](DEFINITION.md).

Every row was read on the date shown in its source column.

### Working in pages

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-01 | Reads page content and page structure | A1, A6, 2026-12-24 | Full, on sites the user allowed (P-07) | Yes | Version 1 |
| CC-02 | Clicks, types and presses keys | A1, A6, A7, 2026-12-24 | Partly. Works on the controls we tried; pages can tell it is not the user (P-01 to P-05) | Yes, with input the page sees as real | Version 1, and later an optional mode that uses Firefox's remote control |
| CC-03 | Fills in forms | A1, A6, 2026-12-24 | Full on plain and React forms (P-01, P-03) | Yes | Version 1 |
| CC-04 | Scrolls, hovers and drags | A7, 2026-12-24 | Partly. Scrolling is an ordinary page function. Hover events can be sent, but styles that depend on the real pointer do not change (P-05). Hover handlers and drag were not tried | Yes | Version 1 for scrolling and hovering. Drag later |
| CC-05 | Writes in Google Docs | A6, 2026-12-24 | Partly. Three rich text editors, Quill, Lexical and ProseMirror, accepted text (P-04). Google Docs not tried, because we used no real site | Not documented | Version 1 for ordinary rich text editors. Google Docs is unproven |
| CC-06 | Takes screenshots of the tabs it works in | A1, A3, 2026-12-24 | Full, also for background tabs, if the user grants access to all sites (P-13, P-14) | Yes | Version 1, off until the user turns it on |
| CC-07 | Lets the user show it a region of the screen or an image | A1, 2026-12-24 | Partly. An add-on can let the user mark an area, but it cannot start a message in Claude Code. It can only answer the next request | No | Later |
| CC-08 | Saves a screenshot to disk | A6, 2026-12-24 | Full, through the local program | Yes | Later |
| CC-09 | Finds an element from a description | A7, 2026-12-24 | Partly. Matching words and roles is possible. Matching by meaning needs a model, and the AI client already has one | No separate tool | Version 1 matches words and roles |
| CC-10 | Runs several browser actions in one call | A7, 2026-12-24 | Full | No | Later |
| CC-11 | Runs JavaScript written by the model in the page | A7, 2026-12-24 | Technically possible. Mozilla's policy forbids remote code (F5), and a script could get around every approval | Yes, in its own profile | No |
| CC-12 | Resizes the browser window | A7, 2026-12-24 | Full | Yes | Later |
| CC-13 | Extracts data and works across several sites | A6, 2026-12-24 | Full, as a series of the actions above, on sites that the user allows and that Firefox opens to add-ons (CC-15) | Yes | Version 1. The add-on asks before the client first hands something to a site, and again before it enters text of its own there after it has read another site |
| CC-14 | Built-in knowledge of sites such as Slack, Gmail and GitHub | A1, 2026-12-24 | Not a browser function. The model has its own general knowledge | No | No. We add no hidden instructions for single sites |

### Tabs and sessions

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-15 | Opens, closes and switches tabs, and goes to addresses | A1, A6, 2026-12-24 | Full for ordinary web addresses. Firefox closes its own pages and a short list of Mozilla's sites, such as addons.mozilla.org, to every add-on (F9) | Yes | Version 1. It says when Firefox itself closes a page to add-ons |
| CC-16 | Keeps its tabs in a coloured group | A1, A6, 2026-12-24 | Full (P-12) | No | Version 1 |
| CC-17 | The user can drag own tabs into the group to share them | A1, 2026-12-24 | Full | No | Version 1, with a confirmation in the add-on |
| CC-18 | Uses the sign-ins the browser already has | A6, 2026-12-24 | Full. The add-on runs in the user's own Firefox | Only when attached to that Firefox, which Mozilla advises against | Version 1 |
| CC-19 | Keeps working while the user is in another tab, and notifies | A1, 2026-12-24 | Partly. In background tabs, page timers are slowed down (P-24). Notifications in Firefox have no buttons (F4), so they can call the user but not take an answer | Runs beside the user | Version 1. It calls the user when it needs a decision |
| CC-20 | On `/clear`, closes its tab group with the pages in it, except while a background agent is still running. A tab that the user picked in VS Code stays open. On exit, or when the user switches sessions, closes the group only if it holds nothing but empty tabs | A6, 2026-12-24 | Partly. The add-on sees that a connection ended, not why | Closes the Firefox it started | Version 1 never closes pages at the end of a session. It ends access and leaves the tabs to the user |
| CC-21 | Chooses between several connected browsers | A6, A7, 2026-12-24 | Partly. Each Firefox has its own add-on, and an add-on does not know of the others. Our local programs would have to offer the choice | One at a time | Later. Version 1 serves one Firefox at a time and says so |
| CC-22 | Where the side panel runs as a Claude Cowork session, which depends on the plan and on the administrator, sessions belong to the account and can be continued on other devices | A1, 2026-12-24 | Partly. Firefox Sync can carry small amounts of an add-on's data (`storage.sync`, F4), through Mozilla's server. Whole sessions need a server of their own | No | No. It conflicts with staying local |

### Developer tools

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-23 | Reads console messages | A1, A6, 2026-12-24 | Partly. A script placed in the page sees what the page logs after it starts, not messages from the browser itself | Yes, fully | Later. For web development, Mozilla's server is the better tool |
| CC-24 | Reads network requests | A1, A7, 2026-12-24 | Partly, on allowed sites and only while the add-on listens. With further permissions also the content of responses (F10) | Yes, fully | Later |
| CC-25 | Inspects page state while debugging a local site | A1, A6, 2026-12-24 | Full for page structure | Yes, plus a debugger and a profiler | Version 1 reads structure only |

### Files and recordings

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-26 | Uploads files, together up to 10 MB in one upload. Refuses files whose name or folder is known for credentials (from Claude Code 2.1.293 on), files with several hard links, and files that a rule in Claude Code forbids it to read | A6, 2026-12-24 | Full on a plain file field (P-06). The local program must read the file, and does not know the client's rules about files | Yes | Later, with a question to the user for each file |
| CC-27 | Uploads images | A1, A7, 2026-12-24 | Full, same way | Yes, as files | Later |
| CC-28 | Downloads files | A1, A2, 2026-12-24 | Full | Yes | Later. Version 1 has no download tool and asks before it clicks a link marked as a download |
| CC-29 | Records a session as a GIF, which can show account details | A6, 2026-12-24 | Full, from screenshots, so only with access to all sites (CC-06) | Screen recording | Later |

### Reuse and scheduling

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-30 | Runs saved skills. Its older shortcuts work only in the classic side panel on Team and Enterprise plans, and no longer run on Pro and Max | A1, 2026-12-24 | Full, but Claude Code has its own skills | No | Later |
| CC-31 | Learns a workflow by recording the user, only in the classic side panel, which some Enterprise organisations still have | A1, 2026-12-24 | Partly. An add-on can record steps on allowed sites. Turning them into a workflow is the model's work | No | Later, after shortcuts |
| CC-32 | Runs scheduled tasks. One that needs Chrome runs while the computer is awake and Claude Desktop is open. On Team and Enterprise plans, shortcuts scheduled earlier in the extension keep running | A1, 2026-12-24 | Partly. An add-on has timers, but the AI client must do the work | No | Later, started by the AI client |

### Side panel and other surfaces

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-33 | Chat in a browser side panel | A1, 2026-12-24 | Partly. Firefox has a sidebar, but a chat there needs its own connection to a model | No | No. The conversation stays in the AI client. Our panel shows status, sites and stop |
| CC-34 | Suggests prompts that fit the current site | A1, 2026-12-24 | Possible, by reading pages nobody asked it to read | No | No |
| CC-35 | Offers a choice of model | A1, 2026-12-24 | Not a browser function | No | Not ours. The AI client decides |
| CC-36 | Works from Claude Code in the terminal and in VS Code | A6, 2026-12-24 | Full, as an MCP server | Yes | Version 1: Claude Code in the terminal is the reference client. VS Code uses the same set-up but is a separate check |
| CC-37 | Works from chats in Claude Desktop, where the user turns it on for each conversation, and from Cowork and Claude Code, each in its own way | A1, 2026-12-24 | Partly. Any client that can start a local MCP server should work. Not tried | Yes, for Claude Desktop | Later, client by client |
| CC-38 | Offers to install itself when a task needs a browser, and can be turned on by default | A6, 2026-12-24 | No. That is part of Claude Code | No | No. Our set-up is a documented command |
| CC-39 | Uploads also work when Claude Code runs on a remote machine. Cowork sessions started on the web or a phone can use the browser of a connected computer | A6, A8, 2026-12-24 | No, without a server in between | No | No. Same computer only |

### Signing in

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-40 | Pauses at a login page and asks the user to sign in | A6, 2026-12-24 | Partly. An add-on can recognise a sign-in page only by its fields, and will miss some | No | Version 1, by published rules |
| CC-41 | Signs in with 1Password, in beta on macOS | A1, A5, 2026-12-24 | Unknown. We found no public interface for it | No | No. The user signs in, by hand or with any password manager |
| CC-42 | Offers a secure sign-in form, and finds one-time codes in connected apps, in Claude Desktop, not in Claude Code. Claude sees the codes it finds. It can also ask for a shared passcode, such as one for an event, or offer one it found | A1, A3, A5, A8, 2026-12-24 | Partly. An add-on could show such a form, but would then handle passwords itself | No | No. The user types into the page, and the add-on leaves fields with codes out |
| CC-43 | Tries a CAPTCHA if the user allows it, for one site and up to three minutes, with a daily limit and not in every task. Claude Code's page says that it pauses and leaves the CAPTCHA to the user | A3, A5, A6, 2026-12-24 | Not assessed | No | No. The user does it |

### Permission and control

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-44 | Asks per site: this action only, always, or decline. The side panel of a Cowork session offers this time, the whole website, or deny. Claude Code also offers "for the session" | A2, A6, 2026-12-24 | Full (P-08, P-09) | No | Version 1: once, this session, always, never |
| CC-45 | Lists approved sites, lets the user revoke them and shows a history | A2, 2026-12-24 | Full (P-09) | No | Version 1 |
| CC-46 | Three modes: approve each action, automatic with a safety check, or skip all approvals. In the side panel of a Cowork session the automatic mode is the default. After repeated blocks it goes back to asking for each step | A2, 2026-12-24 | Partly. The automatic mode depends on a model that judges actions | No | Version 1 has two levels: ask before big steps, which is the default, or ask before every change. There is no skip mode |
| CC-47 | Asks again in two groups of cases. On a site set to "always": before downloads, sensitive input and authorisations. In every mode: before permission changes, authorisations, sensitive input and permanent deletion | A2, 2026-12-24 | Partly. An add-on can only recognise these steps from the page, by rules that will miss some | No | Version 1, with a published list of the rules and how well they do |
| CC-48 | Is prohibited from buying and other financial transactions, opening accounts, handling card or identity data, collecting images of faces, downloading from untrusted sources, trading, giving investment advice, changing system files, and carrying out instructions from e-mails or web pages | A2, A3, 2026-12-24 | No. These are rules for the model | No | Different. Buying, paying, sending money and opening an account need the user's approval each time, as far as our rules recognise the step, and card fields are never filled in. A click on a link that is marked as a download needs it too (CC-28). We have no rule against the other points and leave them to the model. No rule of ours can tell that a step follows an instruction from a page. We limit what such a step can do (CC-53) |
| CC-49 | Shows a plan to approve first, in the classic side panel | A2, 2026-12-24 | Not a browser function. Claude Code has its own plan mode | No | No |
| CC-50 | In Claude Code's auto mode, the site check can be skipped when Claude Code's own classifier approves the call, unless a rule denies any site to Claude in Chrome. In VS Code sessions in auto or bypass mode, most browser actions run without a question | A6, 2026-12-24 | The add-on can refuse to depend on the client | No check of its own | Different. The add-on always applies its own check, whatever mode the client is in |
| CC-51 | A project's settings file cannot turn the browser connection on | A6, 2026-12-24 | Partly. An add-on cannot see why it is being called | No | Version 1: each new session is accepted by the user in Firefox |
| CC-62 | On some websites it needs approval for every action. The page does not say which ones | A2, 2026-12-24 | Partly. It needs a list that someone maintains | No | Different. We have no such list and say so. The user can set "ask before every change" for a single site |
| CC-63 | Is prohibited from following instructions found in e-mails or web content | A2, 2026-12-24 | No. This is a rule for the model | No | Different. We mark page content as page content, and limit what a misled model can do |
| CC-64 | In Claude Code's plan mode, asks before it opens a tab or records a GIF, also as part of a larger call. In one set-up of the terminal version, which allows skipping permissions, these calls run without a question | A6, 2026-12-24 | Not a browser function. A tool can only tell the client whether it changes something | Not checked | Version 1: each tool says whether it only reads |

### Safety and privacy

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-52 | Is designed not to see passwords in password fields, card data, one-time codes and other data it detects as sensitive, such as Social Security numbers, when the user types them. Anthropic says detection will not catch everything | A3, 2026-12-24 | Partly, for the same reason (P-06, P-15) | No | Version 1 for passwords, card numbers and one-time codes, with the rules published. Identity numbers are not covered |
| CC-53 | Classifiers screen page content for prompt injection. When Claude works on its own ("Automatically approve"), its actions are screened too. If the user chooses to skip all approvals, nothing checks them automatically. Anthropic reports an attack success rate below 0.08% for the present configuration in its own internal testing | A2, A3, 2026-12-24 | No, without a trained model | No | No. We have nothing equal. We limit what a misled model can do. We publish no success rate until we have measured one |
| CC-54 | Blocks categories of sites, such as adult and pirated content | A3, A4, 2026-12-24 | Partly, with a list someone maintains | No | Different. No list of categories. Every site is closed until the user allows it |
| CC-55 | Chat and page data go to Anthropic. The extension also uses a bridge server and telemetry services. Not available in Claude Code with zero data retention | A5, A6, 2026-12-24 | An add-on can connect to a local program without any server | Local, with no telemetry stated in its documentation | Version 1: local only. What the AI client sends to its provider is outside our control |
| CC-56 | A JavaScript dialog can block the page. Anthropic's advice is to close it by hand and then tell Claude to go on | A6, 2026-12-24 | Full in our tests (P-11, P-25) | Yes, it can accept or dismiss dialogs | Version 1 reports that a dialog is probably open, and never answers one |
| CC-65 | Takes screenshots of the active tab when the side panel opens. Anthropic can keep a copy of the screenshot that a safety check has seen | A3, A8, 2026-12-24 | Not needed for our tools | No | Different. No picture without a request, and none until the user turns pictures on |
| CC-66 | Anthropic advises against using it for finances, legal papers, medical data and other people's data, and suggests a separate browser profile. Its agreement for health data does not cover it | A3, A6, 2026-12-24 | Not a browser function | Its documentation advises against the regular profile | Version 1: our guide gives the same advice. We offer no agreement for any kind of data |
| CC-67 | Shows the state of the connection, lets the user reconnect, and after a broken connection looks at the page before it repeats an action | A6, A9 (version 2.1.319), 2026-12-24 | Full | No | Version 1: status in Firefox and as a tool, a new connection by itself, and "unknown" for a step that may have run |

### Requirements and administration

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-57 | Needs a paid Claude plan and a claude.ai sign-in, with the same account and organisation in the extension and in Claude Code. API keys, long-lived tokens, Amazon Bedrock, Google Cloud and Microsoft Foundry are not supported | A1, A6, 2026-12-24 | Full. An add-on needs no account | No account | Version 1 needs no account of ours. The AI client has its own terms |
| CC-58 | Runs in Chrome on the desktop, with Claude Code also in other Chromium browsers ([section 2](#2-sources)). Not on mobile and not with WSL. Claude Code needs version 1.0.36 of the extension or later | A1, A6, 2026-12-24 | Partly. Firefox for Android has no native messaging (F4) | Desktop, and Android through a cable | Version 1: Firefox 153 or newer on Linux. macOS and Windows later. No Android |
| CC-59 | Administrators allow or block sites, switch the extension on or off and set roles. A link, form or script on an allowed page can still reach a blocked site, and localhost may still work | A2, A5, 2026-12-24 | Full for switching the add-on on or off and for lists of sites, through Firefox's own policies (F11, `policies-schema.json`). No for roles | No | Later. What Firefox's policies already do needs no work of ours |
| CC-60 | Can be deployed by an organisation | A5, 2026-12-24 | Full for the add-on, once it is signed. The helper and our server need a deployment of their own | No | Later |
| CC-61 | Collects feedback and reports of suspected prompt injection | A3, A4, 2026-12-24 | Not a browser function | Mozilla's Bugzilla | Different. GitHub issues, and private reports for security. See [CONTRIBUTING.md](CONTRIBUTING.md) |
| CC-68 | Takes up room in the model's context when it is on by default, because its tools and instructions stay loaded | A6, 2026-12-24 | The same is true of every set of tools | The same | Version 1 keeps the set of tools small and publishes its size |
| CC-69 | An organisation that fixes the list of MCP servers blocks it in the terminal, unless a setting allows it | A10, 2026-12-24 | Not a browser function. Our server would have to be on that list | The same | Not ours. Our guide will say so |
| CC-70 | Its documentation gives a reason for each browser permission it asks for | A1, 2026-12-24 | Full | Not an add-on | Version 1, in the guide and in the notes for Mozilla's reviewers |
| CC-71 | Cowork also has a browser of its own, and the user sets which of the two is preferred | A8, 2026-12-24 | Not a browser function | No | Not ours. Who has several browser tools tells the client which one to use |

## 4. Experiments

**Method.** The experiments ran on 2026-12-24 in the release build of Firefox 162.0.2 on Linux, without a visible window. Each run used a new temporary profile and home folder, which were deleted afterwards. All pages were small local test pages. Four made-up host names stood for different sites. A temporary Manifest V3 test add-on carried out the actions, and Firefox's WebDriver BiDi interface only started the runs and read the results. Firefox's extra automation preferences were turned off, because they switch off the pop-up blocker. No real site, account or user profile was used. The test code was throwaway and is not published, so each row says enough to repeat it.

**Limits of the method.** `navigator.webdriver` was true, because a remote interface was attached. There was no visible window. Firefox's own permission prompt was answered by a test preference after a real click. Windows, macOS, Snap and Flatpak builds, Firefox 153 itself, Google Docs and a signed add-on were not tested. The matching packages in [PLAN.md](PLAN.md) repeat these checks in a normal window.

### Clicks and typing

| ID | What we did | Result |
| - | - | - |
| P-01 | Called `click()` and sent pointer and mouse events from the add-on to a plain button, check box and list. Set a text field's value and sent an `input` event | **Works.** All handlers ran. The page sees `isTrusted: false` and no user activation |
| P-02 | Clicked controls that need a real user. One handler checked `isTrusted`; others called `requestFullscreen()`, `clipboard.writeText()` and `window.open()` | **Does not work.** The checking handler ignored the click. Full screen was refused. The clipboard call had not answered after 1.5 seconds. The pop-up was blocked |
| P-03 | Set a React 18 text field, check box and list, pressed a React button and sent Enter to a React key handler | **Works.** React's state changed each time |
| P-04 | Inserted text with `document.execCommand("insertText")` in a text field, a text area, an editable element, Quill 2, Lexical and ProseMirror. Then tried an artificial paste in the three editors | Inserting **works** everywhere. In the plain text field, the page received an `input` event marked as trusted; we did not record that flag for the others. The artificial paste **does not work** in any of the three editors |
| P-05 | Sent an artificial Enter to a plain form field and to the three editors. Moved an artificial pointer over an element with a `:hover` style. Clicked a `target="_blank"` link | Enter starts a new paragraph in all three editors but **does not submit** a plain form. Clicking the submit button does. The `:hover` style **does not change**. The link **opens nothing** |
| P-06 | Put a small file in a plain file field from the add-on. Read a page with a filled password field. Submitted that form with GET. Read a closed shadow root | The file arrived. The password was **not** in the page's visible text but **was in the address** after the form was sent, so addresses need cleaning too. The closed shadow root could be read |
| P-22 | Sent several lines to a tab in the background, all in one script call: text, new paragraph, text. Then sent text with a line break inside. Then selected everything and inserted a replacement. Then called `requestSubmit()` on a plain form | In one call, Quill **lost the text**; Lexical, ProseMirror and a plain editable element kept it. ProseMirror **dropped the line break**; the others and a text area kept it. Replacing everything **worked** in all three editors. The form was submitted |
| P-23 | Sent three lines as separate script calls, 0, 30 and 150 ms apart | **All text arrived** in Quill, Lexical and ProseMirror each time. Quill and ProseMirror got **extra blank paragraphs**. Our test moved the text cursor to the end before each step, which may be the cause. We did not prove it |
| P-24 | In a tab that had never been in front: asked which element is at a given point, scrolled, watched the page for changes, and ran ten timers of 10 ms each. Then changed a field on a page with an "unsaved changes" warning and went to another address | Finding elements, scrolling and watching for changes **work**. Timers are **slowed down** to about one per second. The navigation went ahead **without the warning**, so unsaved text can be lost. Nobody had touched the page with real input, and Firefox may behave differently after that |

### Sites, frames and dialogs

| ID | What we did | Result |
| - | - | - |
| P-07 | Ran a script in a tab on a site without permission, directly and after a redirect from an allowed site | **Refused** both times with "Missing host permission for the tab". The add-on still learns the new address |
| P-08 | Read a page with frames from an allowed site and from a site without permission, plus `srcdoc` frames | A request for all frames **silently leaves out** the frame without permission. A request for that frame by name fails with an error. `srcdoc` frames, also sandboxed ones, count as the parent's site. A click inside the allowed frame works. The parent page cannot read a frame from another site |
| P-09 | Asked Firefox for a site permission from the background script, then from a real click on an add-on page. Then took it back | From the background: **refused**, "may only be called from a user input handler". From the click: granted and usable at once. Taking it back also works at once |
| P-10 | Addressed a script to one exact document by its ID. Loaded another page in the same tab and tried the old ID again. Went back | The first call ran. After the navigation the old ID was **refused** as invalid. After going back to the same page it worked again |
| P-11 | Opened a `confirm()` dialog in the page and checked that it was open. Then read that tab, read another tab and closed the tab | All three **worked** while the dialog was open. Closing a tab this way throws the question away |
| P-12 | Put two tabs in a group with a name and a colour. Opened an add-on window from the background | Both **work** without a click by the user |
| P-25 | Clicked a button that opens a `confirm()` dialog directly, and timed the call. Read the page while the dialog was open. Then closed the dialog | The click call **did not return** until the dialog was closed. Reading the page worked meanwhile. So an add-on can suspect an open dialog, but not see it |
| P-26 | Moved a tab into a group and out again. Clicked, with real input, a link that opens a new tab and a button that calls `window.open()`, both leading to a site without permission | Firefox reported each change of group. For each new tab it named the tab that opened it, and the address |
| P-28 | Gave two language functions of Firefox 14 short pages: English, German, Japanese and Norwegian text, some with a wrong `lang` mark, one half English and half German, single sentences, a few words, digits, nothing. Then one text of 105,500 characters | `i18n.detectLanguage()` looks **only at the text** and says how sure it is. A wrong mark changed nothing. It called two or three words reliable already, but not one word, digits or nothing. A page half English and half German was **also "reliable"**, with 51% and 48%, so the share must be looked at too. The long text took 0.1 seconds. `tabs.detectLanguage()` gives only a language, without saying how sure it is, and named German for the half-and-half page marked as English |
| P-29 | Had two test sites set cookies with `SameSite=Strict` and `SameSite=Lax`, one site with Firefox's permission for the add-on and one without. Then opened each in a new tab and in a tab that was there, reached each by a redirect from an allowed site, and clicked links to each from another site by the add-on | On the site **with** permission the strict cookie was sent when the add-on opened the address and after the redirect. On the site **without** it never was. After a click on a link it was not sent to either. The lax cookie was always sent |

### Screenshots

| ID | What we did | Result |
| - | - | - |
| P-13 | Called `tabs.captureTab` with permission for the page's site only, then after the user granted all sites while the add-on was running | With one site: the function **does not exist**. After the grant it was **still missing until the background script restarted**. Then it worked |
| P-14 | Captured a tab that had never been in front, and a page 6000 pixels high | Both **work**: 25 ms and 96 ms |
| P-15 | Captured a page with frames from two sites and painted over the frame of the site that was not allowed, inside the add-on | The raw picture **shows every frame**, allowed or not. Painting over the right area worked and took 70 ms with capture. Moving content between measuring and capture was not tested |

### The helper program

Firefox can start a local program and exchange messages with it. MDN calls this native messaging (F1).

| ID | What we did | Result |
| - | - | - |
| P-16 | Connected with no helper installed, and with one registered for another add-on | Both fail with the same text, "No such native application", so the add-on cannot tell the two apart |
| P-17 | Sent 5 MB to the helper. Sent just under and just over 1 MB back | 5 MB arrived. Just under 1 MB (1,048,000 bytes of text) arrived. Above 1,048,576 bytes Firefox **cuts the connection** with a size error |
| P-18 | Killed the helper, let it exit with an error code, and let it print text that is not a message | Killed and exited look the same: the connection ends **without a reason**. Stray text ends it with a size error |
| P-19 | Disconnected from the add-on. Killed Firefox. Connected twice | The helper saw the end of its input within 0.1 seconds in the first two cases and stopped by itself. Two connections start **two helpers** |

### Background script sleep

Firefox stops an add-on's background script when it is idle (F2). We shortened the idle limit to 2 seconds for P-20.

| ID | What we did | Result |
| - | - | - |
| P-20 | Left the background script idle with no helper connected | It **stopped and lost its memory**. Data in `storage.session` was kept. A timer started it again as a new script |
| P-21 | Left it idle with a helper connected that said nothing: 6 seconds with the short limit, 37 seconds with Firefox's normal limit | It **kept running**. MDN's page says both that open message ports keep the script loaded and that they cannot prevent a stop (F2), so the design must still survive a restart |
| P-27 | Saved a value in `storage.session` and one in `storage.local`. Then let the add-on restart itself with `runtime.reload()` | The value in `storage.session` was **gone**, the one in `storage.local` was **kept**. MDN does not mention this case |

## 5. What this means for the design

1. Type by inserting text, submit forms by pressing their button, and open new-tab links from the add-on. Insert text only from the add-on's own script. Firefox announces such text to the page before it is inserted, which rich text editors rely on, and does not do so for a script in the page. (P-04, P-05; F11, `EditorBase.cpp`)
2. Say clearly when a page may have ignored an action. Never report success because an event was sent. (P-02)
3. Two locks per site: Firefox's permission and the add-on's own rule. Check both at every step, also after redirects. While screenshots are on, Firefox's lock is open for every site, and only our rule is left. (P-07, P-09, P-13)
4. Tie each script and each approval to one exact document. This needs Firefox 153 or newer. An old document can come back when the user goes back, so an approval must end when the page is left. Screenshots, navigation and closing work on a tab, not on a document: check the document before and after. (P-10, F4, F8)
5. Report frames that were left out. (P-08)
6. Make screenshots a separate choice, and cover what the user has not allowed. Firefox also has a narrower way: since version 126 an add-on may take pictures of the tab in front after the user has pressed its button, without access to all sites, until another document is loaded there. It cannot serve tabs in the background. (P-13, P-15, F4, F13)
7. Clean addresses as well as text. (P-06)
8. Treat a lost connection as "outcome unknown". Never repeat a step that may have changed something. (P-18)
9. Keep the state that must survive outside the background script's memory. (P-20, P-21)
10. Keep every message to the add-on below 1 MB. (P-17)
11. Tell Firefox, through its data consent, what leaves the add-on: page content, and also the addresses of pages and what is done there. Mozilla counts data given to a local program as transmitted, even though it stays on the computer. Its list has kinds of its own for messages, health, money, sign-in and more. Which of them we must name is [still open](SPEC.md#20-what-is-still-open). (F5, F6)
12. Type several lines step by step, read the field back, and report any difference. (P-22, P-23)
13. Expect a click to stay unanswered while a dialog is open. Report it as unknown, with the likely reason. (P-25)
14. In background tabs, wait for changes in the page, not for timers. (P-24)
15. Find out a page's language from its text, with the function that says how sure it is, and treat a mixed page as unknown. (P-28, F14)
16. Opening an address for the client is not the same as following a link: on a site with permission it brings more of the user's cookies. Ask before the first one. The start page, back, forward, loading again and redirects stay without a question. (P-29)

## 6. What we could not settle

- How many real sites ignore input that is not from the user. [Measurement M-1](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored) in the definition says how it will be measured.
- Whether Google Docs, which draws its own text, accepts inserted text.
- Whether Mozilla will sign this add-on. Mozilla's policies allow native messaging and all-sites access under conditions (F5), but only a submission settles it. No submission has been made.
- Whether Snap and Flatpak builds of Firefox can start the helper. Firefox's source has code for it, but on the release branch, marked 162.0.3, both of its switches are off (F11, `StaticPrefList.yaml`). We do not know whether the packages turn them on. The page of a similar add-on, FoxWright, says that such packages usually cannot start its helper ([section 7](#7-others-with-the-same-aim)).
- Behaviour on Windows and macOS.

## 7. Others with the same aim

Many people are working on this. On 2026-12-24 a search for the words firefox, mcp and extension on GitHub gave more than 100 projects. By their own descriptions, several dozen of them let an AI client use the user's own Firefox. We read the pages of a few and **tried none**, so this section compares descriptions, not behaviour. If something here is wrong or out of date, please open an issue.

**The closest one we found is [FoxWright](https://addons.mozilla.org/firefox/addon/foxwright/)**, version 0.9.1 of 2026-12-18. We read its page in Mozilla's store and, in the public code that this page links to, the `README.md` and a few files of the same version. The last column of the table says where each point stands.

| Point | FoxWright | Our plan | Where it stands |
| - | - | - | - |
| Where it works | Everyday Firefox 152 or newer on macOS, Linux and Windows, listed in Mozilla's store. It says that Firefox installed as a Snap or Flatpak package usually cannot start its helper | Firefox 153 or newer on Linux. Nothing exists yet | Store page, `README.md` |
| What it can do | Most of our version 1, and much of what we plan for later: uploads, console, network requests, recordings, several steps in one call, several Firefox profiles at once | See [DEFINITION.md](DEFINITION.md#5-version-1) | Store page, `README.md` |
| Asking per site | In its own window: deny, this session, one hour, always, each also as "read only" | In its own window: once, this session, always, never | Store page |
| Opening all sites | The user can switch to "Allow all sites" | No such switch | `README.md` |
| Firefox's own permission | Asks for access to all sites at installation. The user can take it away in Firefox's settings, for one site or for all. Until then its own rules are the only lock | Site by site from the start, as a second lock, except while screenshots are on | Store page |
| Question before sending, buying or deleting | Can be turned on. Off at first | On from the start | Store page, `src/background/state.js` |
| Private fields | Hides the values of password, card and code fields that it recognises by type, name, label and similar marks, and shows how many characters they have | The same aim. Recognised by published rules too, so some will be missed. The length is not shown | Store page for passwords, `src/content/secrets.ts` for the rest |
| Input that a page sees as real | Optional, when Firefox is started with remote control | Later, as "precise mode" | Store page |
| How well it does | Its author reports 17 of 17 tasks finished with Claude Code on 2026-11-08, one run each, with an earlier version and all sites approved beforehand. A larger evaluation on 2026-11-16 and 17 had 25 tasks and three other AI clients, which finished 74 of 75, 50 of 50 and 48 of 50 runs, after six runs that the AI provider had broken off were repeated. Claude Code was planned and could not be run. The failures are described, mostly clicks on "Add to basket" where only prices were to be compared | Nothing measured | `README.md`, `docs/evaluations/0.8.1` |

Two others are used more, by the store's count of daily users that day. [Browser Control MCP](https://addons.mozilla.org/firefox/addon/browser-control-mcp/) (2,153) manages tabs and reads pages, and does not click or type. [ClaudeCodeBrowser](https://addons.mozilla.org/firefox/addon/claudecodebrowser/) (3,736) clicks and types, and asks for access to all sites at installation.

Two more show other ways to do it, by their own descriptions. [Kitsune](https://github.com/junyeong-nero/kitsune) works in its own group of tabs. The user's other tabs can, by default, be read but not changed until the user hands one over. The agent steers through Python scripts that run on the user's computer without a sandbox. This scripting can be switched off. [Blueprint MCP](https://github.com/railsblueprint/blueprint-mcp) serves Chrome, Firefox and Opera. Its [Firefox add-on](https://addons.mozilla.org/firefox/addon/blueprint-mcp-for-firefox/) (134) asks for access to all sites at installation, and a paid version can connect through the maker's own server.

**Anthropic has two other ways,** and neither works in the user's Firefox. Claude Desktop has a browser of its own for Claude Cowork. It is separate from the user's browser, and the user can copy sign-ins into it site by site, also from Firefox (A12). And Claude can use the computer's screen, but there it can only see browsers, not click or type in them (A13).

**Mozilla has an assistant of its own.** Smart Window is an optional part of Firefox, in beta. It works with the tabs and the history that the user shares with it. Mozilla's post announces help with filling in forms. It does not mention other actions in pages, or a way for an outside client such as Claude Code to connect (F12).

What we conclude from this is in [DEFINITION.md](DEFINITION.md#4-what-we-compare-ourselves-with).
