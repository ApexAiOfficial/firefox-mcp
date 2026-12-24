# Assessment

> **Draft for review.** This is a plan. The add-on is not built. Nothing here is a claim about a working product, except the results of the small experiments in [section 4](#4-experiments).

This page answers four questions with evidence:

1. What does Claude in Chrome do today?
2. Which of that can a Firefox add-on do?
3. What does Mozilla's server in this repository already do?
4. What will we do about each point?

The project is independent. It is not a Mozilla or Anthropic product and is not endorsed by either. "Claude in Chrome" is Anthropic's browser extension. "Mozilla's server" is the MCP server in this repository, which this fork takes from [mozilla/firefox-mcp](https://github.com/mozilla/firefox-mcp).

## 1. The short answer

**A Firefox add-on can cover the core of Claude in Chrome:** reading pages, opening and switching tabs, clicking, typing, filling in forms, scrolling and screenshots, in the user's own Firefox with the user's own sign-ins.

**It cannot match everything.** The main gaps:

- **Real input.** Chrome extensions can use the browser's debugging interface to send input the page sees as real. Firefox has no such interface for add-ons. A page can tell our clicks from the user's clicks, and some will ignore them ([P-02](#4-experiments)).
- **Trained safety checks.** Anthropic screens page content and actions with its own classifiers. We have no trained model and will not pretend that fixed rules are the same thing.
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
| F1 | MDN, [Native messaging](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging) | none shown |
| F2 | MDN, [Background scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_scripts) | none shown |
| F3 | MDN, [tabs.captureTab()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/captureTab) | none shown |
| F4 | MDN, [browser compatibility data](https://github.com/mdn/browser-compat-data), version 8.1.14 | 2026-12-17 |
| F5 | Mozilla Extension Workshop, [Add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/) | none shown |
| F6 | Mozilla Extension Workshop, [Firefox's built-in consent for data collection](https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/) | none shown |
| F7 | Mozilla Extension Workshop, [Signing and distribution](https://extensionworkshop.com/documentation/publish/signing-and-distribution-overview/) | none shown |
| F8 | Mozilla Bugzilla, [bug 1891478](https://bugzilla.mozilla.org/show_bug.cgi?id=1891478), document IDs for extensions: fixed in Firefox 153 | 2026-12-23 |
| M1 | This repository, [docs/tools.md](../tools.md) and the root [README.md](../../README.md) | commit `cd3bc80` of Mozilla's repository |

Anthropic's pages disagree on one point. A1 says Claude in Chrome is not supported on other Chromium browsers. A6 lists Microsoft Edge, Brave, Arc, Vivaldi and Opera as working with Claude Code. We take no position on which is right.

## 3. What Claude in Chrome does, and our answer

How to read the columns:

- **Firefox add-on**: what an add-on can do, whoever writes it. *Full*, *partly* or *no*. "P-" numbers point to our experiments. Where no experiment is named, the verdict rests on Mozilla's documentation (F1 to F7) and has not been tried by us.
- **Mozilla's server**: what the server in this repository does today, in a separate or remote-controlled Firefox (M1).
- **Our answer**: *version 1*, *later* or *no*. The scope itself is defined in [DEFINITION.md](DEFINITION.md).

Every row was read on the date shown in its source column.

### Working in pages

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-01 | Reads page content and page structure | A1, A6, 2026-12-24 | Full, on sites the user allowed (P-07) | Yes | Version 1 |
| CC-02 | Clicks, types and presses keys | A1, A6, 2026-12-24 | Partly. Works on the controls we tried; pages can tell it is not the user (P-01 to P-05) | Yes, with input the page sees as real | Version 1, and later an optional mode that uses Firefox's remote control |
| CC-03 | Fills in forms | A1, A6, 2026-12-24 | Full on plain and React forms (P-01, P-03) | Yes | Version 1 |
| CC-04 | Scrolls, hovers and drags | A7, 2026-12-24 | Partly. Scrolling is an ordinary page function. Hover events can be sent, but styles that depend on the real pointer do not change (P-05). Hover handlers and drag were not tried | Yes | Scroll and hover in version 1. Drag later |
| CC-05 | Writes in Google Docs and other rich editors | A1, A6, 2026-12-24 | Partly. Quill, Lexical and ProseMirror accepted text (P-04). Google Docs not tried, because we used no real site | Not documented | Version 1 for ordinary rich editors. Google Docs is unproven |
| CC-06 | Takes screenshots of the tabs it works in | A1, A3, 2026-12-24 | Full, also for background tabs, if the user grants access to all sites (P-13, P-14) | Yes | Version 1, off until the user turns it on |
| CC-07 | Lets the user show it a region of the screen or an image | A1, 2026-12-24 | Partly. An add-on can let the user mark an area, but it cannot start a message in Claude Code. It can only answer the next request | No | Later |
| CC-08 | Saves a screenshot to disk | A6, 2026-12-24 | Full, through the local program | Yes | Later |
| CC-09 | Finds an element from a description | A7, 2026-12-24 | Partly. Matching words and roles is possible. Matching by meaning needs a model, and the AI client already has one | No separate tool | Version 1 matches words and roles |
| CC-10 | Runs several browser actions in one call | A7, 2026-12-24 | Full | No | Later |
| CC-11 | Runs JavaScript written by the model in the page | A7, 2026-12-24 | Technically possible. Mozilla's policy forbids remote code (F5), and a script could get around every approval | Yes, in its own profile | No |
| CC-12 | Resizes the browser window | A7, 2026-12-24 | Full | Yes | Later |
| CC-13 | Extracts data and works across several sites | A6, 2026-12-24 | Full, as a series of the actions above, each within the user's permissions | Yes | Version 1 |
| CC-14 | Built-in knowledge of sites such as Slack, Gmail and GitHub | A1, 2026-12-24 | Not a browser function. The model has its own general knowledge | No | No hidden site instructions |

### Tabs and sessions

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-15 | Opens, closes and switches tabs, and goes to addresses | A1, A6, 2026-12-24 | Full | Yes | Version 1 |
| CC-16 | Keeps its tabs in a coloured group | A1, A6, 2026-12-24 | Full (P-12) | No | Version 1 |
| CC-17 | The user can drag own tabs into the group to share them | A1, 2026-12-24 | Full | No | Version 1, with a confirmation in the add-on |
| CC-18 | Uses the sign-ins the browser already has | A6, 2026-12-24 | Full. The add-on runs in the user's own Firefox | Only when attached to that Firefox, which Mozilla advises against | Version 1 |
| CC-19 | Keeps working while the user is in another tab, and notifies | A1, 2026-12-24 | Full | Runs beside the user | Version 1. It notifies when it needs a decision |
| CC-20 | Closes the group on `/clear`, and on exit closes it only if it holds empty tabs. A running background agent, or a tab picked in VS Code, keeps the pages open | A6, 2026-12-24 | Partly. The add-on sees that a connection ended, not why | Closes the Firefox it started | Version 1 never closes pages at the end of a session. It ends access and leaves the tabs to the user |
| CC-21 | Chooses between several connected browsers | A6, A7, 2026-12-24 | Partly | One at a time | Later. Version 1 serves one Firefox at a time and says so |
| CC-22 | Sessions are saved to the account and move between devices | A1, 2026-12-24 | No, without a server | No | No. It conflicts with staying local |

### Developer tools

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-23 | Reads console messages | A1, A6, 2026-12-24 | Partly. A script placed in the page sees what the page logs after it starts, not messages from the browser itself | Yes, fully | Later. For web development, Mozilla's server is the better tool |
| CC-24 | Reads network requests | A1, A7, 2026-12-24 | Partly, on allowed sites | Yes, fully | Later |
| CC-25 | Inspects page state while debugging a local site | A1, A6, 2026-12-24 | Full for page structure | Yes, plus a debugger and a profiler | Version 1 reads structure only |

### Files and recordings

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-26 | Uploads files, up to 10 MB in one upload, and refuses credential files and files with several hard links | A6, 2026-12-24 | Full on a plain file field (P-06). The local program must read the file | Yes | Later |
| CC-27 | Uploads images | A1, A7, 2026-12-24 | Full, same way | Yes, as files | Later |
| CC-28 | Downloads files | A1, A2, 2026-12-24 | Full | Yes | Later. Version 1 has no download tool and asks before it clicks a link marked as a download |
| CC-29 | Records a session as a GIF | A6, 2026-12-24 | Full, from screenshots | Screen recording | Later |

### Reuse and scheduling

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-30 | Runs saved skills. Its older shortcuts work only in the classic side panel on Team and Enterprise plans, and no longer run on Pro and Max | A1, 2026-12-24 | Full, but Claude Code has its own skills | No | Later |
| CC-31 | Learns a workflow by recording the user, in the classic side panel only | A1, 2026-12-24 | Partly | No | Later, after shortcuts |
| CC-32 | Runs scheduled tasks while the computer and the app are open | A1, 2026-12-24 | Partly. An add-on has timers, but the AI client must do the work | No | Later, started by the AI client |

### Side panel and other surfaces

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-33 | Chat in a browser side panel | A1, 2026-12-24 | Partly. Firefox has a sidebar, but a chat there needs its own connection to a model | No | No. The conversation stays in the AI client. Our panel shows status, sites and stop |
| CC-34 | Suggests prompts that fit the current site | A1, 2026-12-24 | Possible, by reading pages nobody asked it to read | No | No |
| CC-35 | Offers a choice of model | A1, 2026-12-24 | Not a browser function | No | The AI client decides |
| CC-36 | Works from Claude Code in the terminal and in VS Code | A6, 2026-12-24 | Full, as an MCP server | Yes | Version 1: Claude Code in the terminal is the reference client. VS Code uses the same set-up but is a separate check |
| CC-37 | Works from Claude Desktop and Cowork | A1, 2026-12-24 | Partly. Any client that can start a local MCP server should work. Not tried | Yes, for Claude Desktop | Later, client by client |
| CC-38 | Offers to install itself when a task needs a browser, and can be turned on by default | A6, 2026-12-24 | No. That is part of Claude Code | No | No. Our set-up is a documented command |
| CC-39 | Uploads also work when Claude Code runs on a remote machine | A6, 2026-12-24 | No, without a server in between | No | No. Same computer only |

### Signing in

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-40 | Pauses at a login page and asks the user to sign in | A6, 2026-12-24 | Full | No | Version 1 |
| CC-41 | Signs in with 1Password, in beta on macOS | A1, A5, 2026-12-24 | Unknown. We found no public interface for it | No | No. The user signs in, by hand or with any password manager |
| CC-42 | Offers a secure sign-in form and finds one-time codes, in Claude Desktop, not in Claude Code | A1, A3, A5, 2026-12-24 | Partly | No | No. The user types into the page, and the add-on leaves those fields out |
| CC-43 | Tries a CAPTCHA if the user allows it, for one site and up to three minutes | A3, A5, 2026-12-24 | Not assessed | No | No. The user does it |

### Permission and control

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-44 | Asks per site: this action only, always, or decline. Claude Code also offers "for the session" | A2, A6, 2026-12-24 | Full (P-08, P-09) | No | Version 1: once, this session, always, never |
| CC-45 | Lists approved sites, lets the user revoke them and shows a history | A2, 2026-12-24 | Full (P-09) | No | Version 1 |
| CC-46 | Three modes: approve each action, automatic with a safety check, or skip all approvals | A2, 2026-12-24 | Partly. The automatic mode depends on a model that judges actions | No | Version 1 has two levels: ask before big steps, or ask before every change. There is no skip mode |
| CC-47 | Still asks before downloads, sensitive input, authorisations, permanent deletion and permission changes | A2, 2026-12-24 | Partly. An add-on can only recognise these steps from the page, by rules that will miss some | No | Version 1, with a published list of the rules and how well they do |
| CC-48 | Is told never to buy, trade, open accounts, handle card data or give investment advice | A2, A3, 2026-12-24 | No. These are rules for the model | No | Different. Buying needs the user's approval each time, and card fields are never filled in |
| CC-49 | Shows a plan to approve first, in the classic side panel | A2, 2026-12-24 | Not a browser function. Claude Code has its own plan mode | No | No |
| CC-50 | In Claude Code's auto mode, the site check can be skipped when Claude Code's own classifier approves the call | A6, 2026-12-24 | The add-on can refuse to depend on the client | No check of its own | Different. The add-on always applies its own check |
| CC-51 | A project's settings file cannot turn the browser connection on | A6, 2026-12-24 | Partly. An add-on cannot see why it is being called | No | Version 1: each new session is accepted by the user in Firefox |

### Safety and privacy

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-52 | Is designed not to see passwords, card data and one-time codes the user types. Anthropic says detection will not catch everything | A3, 2026-12-24 | Partly, for the same reason (P-06, P-15) | No | Version 1, with the rules published |
| CC-53 | Classifiers screen page content and actions for prompt injection. Anthropic reports an attack success rate below 0.08% in its own testing | A3, 2026-12-24 | No, without a trained model | No | No equivalent. We limit what a misled model can do. We publish no success rate until we have measured one |
| CC-54 | Blocks categories of sites, such as adult and pirated content | A3, A4, 2026-12-24 | Partly, with a list someone maintains | No | No category list. Every site is closed until the user allows it |
| CC-55 | Chat and page data go to Anthropic. The extension also uses a bridge server and telemetry services. Not available with zero data retention | A5, A6, 2026-12-24 | An add-on can connect to a local program without any server | Local, with no telemetry stated in its documentation | Version 1: local only. What the AI client sends to its provider is outside our control |
| CC-56 | Needs any open JavaScript dialog closed by hand before it can continue | A6, 2026-12-24 | Full in our tests (P-11, P-25) | Yes, it can accept or dismiss dialogs | Version 1 reports that a dialog is probably open, and never answers one |

### Requirements and administration

| ID | Claude in Chrome today | Source, date read | Firefox add-on | Mozilla's server | Our answer |
| - | - | - | - | - | - |
| CC-57 | Needs a paid Claude plan and a claude.ai sign-in. API keys, Amazon Bedrock, Google Cloud and Microsoft Foundry are not supported | A1, A6, 2026-12-24 | Full. An add-on needs no account | No account | Version 1 needs no account of ours. The AI client has its own terms |
| CC-58 | Runs in Chrome on the desktop, not on mobile and not with WSL | A1, A6, 2026-12-24 | Partly. Firefox for Android has no native messaging (F4) | Desktop, and Android through a cable | Version 1: Firefox 153 or newer on Linux. macOS and Windows later. No Android |
| CC-59 | Administrators allow or block sites, switch the extension on or off and set roles | A2, A5, 2026-12-24 | Partly. Firefox can hand an add-on settings from an administrator | No | Later |
| CC-60 | Can be deployed by an organisation | A5, 2026-12-24 | Full, once the add-on is signed | No | Later |
| CC-61 | Collects feedback and reports of suspected prompt injection | A3, A4, 2026-12-24 | Not a browser function | Mozilla's Bugzilla | GitHub issues, and private reports for security. See [CONTRIBUTING.md](CONTRIBUTING.md) |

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

1. Type by inserting text, submit forms by pressing their button, and open new-tab links from the add-on. (P-04, P-05)
2. Say clearly when a page may have ignored an action. Never report success because an event was sent. (P-02)
3. Two locks per site: Firefox's permission and the add-on's own rule. Check both at every step, also after redirects. (P-07, P-09)
4. Tie each action and each approval to one exact document. This needs Firefox 153 or newer. (P-10, F8)
5. Report frames that were left out. (P-08)
6. Make screenshots a separate choice, and cover what the user has not allowed. (P-13, P-15)
7. Clean addresses as well as text. (P-06)
8. Treat a lost connection as "outcome unknown". Never repeat a step that may have changed something. (P-18)
9. Keep the state that must survive outside the background script's memory. (P-20, P-21)
10. Keep every message to the add-on below 1 MB. (P-17)
11. Tell Firefox, through its data consent, that page content leaves the add-on. Mozilla counts data given to a local program as transmitted, even though it stays on the computer. (F5, F6)
12. Type several lines step by step, read the field back, and report any difference. (P-22, P-23)
13. Expect a click to stay unanswered while a dialog is open. Report it as unknown, with the likely reason. (P-25)
14. In background tabs, wait for changes in the page, not for timers. (P-24)

## 6. What we could not settle

- How many real sites ignore input that is not from the user. [Measurement M-1](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored) in the definition says how it will be measured.
- Whether Google Docs, which draws its own text, accepts inserted text.
- Whether Mozilla will sign this add-on. Mozilla's policies allow native messaging and all-sites access under conditions (F5), but only a submission settles it. No submission has been made.
- How Snap and Flatpak builds of Firefox start the helper.
- Behaviour on Windows and macOS.
