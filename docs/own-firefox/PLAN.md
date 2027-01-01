# Execution plan

> **Draft for review.** Everything on this page is planned. No package has been started.

This page cuts version 1 into 38 small packages, in an order in which each one can be finished, checked and merged by itself. What has to be built is in [SPEC.md](SPEC.md), why it has this shape in [BLUEPRINT.md](BLUEPRINT.md), and what version 1 is for in [DEFINITION.md](DEFINITION.md). There are no dates. How to take a package is in [CONTRIBUTING.md](CONTRIBUTING.md).

**New here?** Six packages need no knowledge of add-ons: [PKG-03](#pkg-03-test-pages-for-reading-and-finding), [PKG-04](#pkg-04-test-pages-with-forms), [PKG-05](#pkg-05-test-pages-with-menus-new-tabs-and-lasting-changes), [PKG-06](#pkg-06-case-table-for-private-data), [PKG-07](#pkg-07-case-table-for-big-steps-in-english), [PKG-34](#pkg-34-word-lists-for-another-language). The two case tables, PKG-06 and PKG-07, can begin today. The three packages with test pages wait for parts (a) and (c) of PKG-01, PKG-05 also for part (b), and the word lists wait for PKG-08 and PKG-09.

## 1. How to read a package

| Row | Says |
| - | - |
| Goal | What it is for, and why it is one piece of work |
| Requirements | The IDs from [SPEC.md](SPEC.md) that this package completes. Each ID stands in exactly one package. Only this one has to show that its whole test passes |
| Prepares | Requirements that a later package completes, although this one builds part of the behaviour. Read them too, and build your part of them. For a package that brings a tool, rule 12 names more |
| To build, Not here | What belongs to it, and what looks as if it did but belongs to another package or to none |
| Parts | Only for large packages: a way to cut it into several pull requests, each with its own requirements and checks |
| Needs first, Starts from | Packages that must be merged before, and what is there when you begin |
| Owns, Must not touch | The only places it may change, and places that are easy to change by mistake |
| Must stay true, Take care | What this package could break, and where mistakes are likely |
| Tests | New tests, tests with hostile input and failures, and the full run that shows whether something older broke |
| Also changes | Documents, settings, saved data and the user guide |
| Good to know | What it takes for granted about packages that are not there yet, and what helps a builder |
| Done when | Numbered checks. Each needs the evidence named behind it, in the pull request |

## 2. Rules for every package

1. **One package, one pull request.** Where a package says so, each part can be its own pull request. The text of the pull request goes through "Done when" number by number, each with its evidence. A check that is not met is named as not met.
2. **The specification decides.** If it is wrong, unclear or impossible to build, stop and propose a change to it in a pull request of its own. A package never changes a requirement, a limit or a test by the way.
3. **Each requirement has a test that carries its ID in its name.** The test is the whole one that the specification describes. The pull request holds a list: each ID of the row "Requirements", its test, the Firefox version and the result. This is part of "Done when" for every package. What Firefox does is tested in a real Firefox. A corrected fault gets a test that fails without the correction.
4. **Stay in the places the package owns.** If something else has to change, the pull request says what and why. Mozilla's files stay as they are.
5. **No personal data, anywhere:** no names, e-mail addresses, home folders, profile folders, computer names, real pages or pictures of them, cookies or tokens. This also holds for logs, test results and commit messages. Tests use a new temporary profile and our own test pages.
6. **Someone else reviews.** For the packages about permission, private data, the border between programs, or what is signed (PKG-08 to PKG-25, PKG-27 to PKG-30 and PKG-37), the reviewer also tries to break it and writes down what was tried. Where a check asks for a second person, the reviewer can be that person.
7. **Corrections go into the same pull request.** Afterwards the checks they touch and the full run are done again.
8. **No new dependency,** no account, no accepted terms and no cost, unless the package names it.
9. **Say only what is true today.** Documents call something finished when its package is merged, not before.
10. **Too large?** Use the row "Parts", or propose in the issue how to split a package. Together the parts must keep every check.
11. **Which rules of the repository hold in `own-firefox/`.** The root `AGENTS.md` and `docs/testing.md` are written for Mozilla's server. Two of their rules do not hold in our folder: our tests lie in `own-firefox/tests/`, and the names and forms of our tools and messages are compared with the specification, because three parts and other people's clients rest on them. PKG-01 writes this into `own-firefox/AGENTS.md`.
12. **A package that brings a tool prepares for it every requirement of PKG-31,** also those that its row "Prepares" does not repeat: closed sites and foreign tabs, private data, the fields of the result, the answer when nothing changes, one result for each call, and the list of the Firefox functions that the tool needs.

The **full run** is `npm test` in `own-firefox/`, on Firefox 153, the current release and the beta version, and Mozilla's own build, tests and lint in the root folder. PKG-06 and PKG-07 can come before it exists. Their full run is the one command that they name.

## 3. Order

| Package | Needs first | Requirements it completes | First-time contributor |
| - | - | - | - |
| **Ground work** | | | |
| [PKG-01](#pkg-01-workspace-test-tools-and-automatic-checks) Workspace, test tools and automatic checks | Nothing | 1 |  |
| [PKG-02](#pkg-02-first-trial-in-a-visible-firefox) First trial in a visible Firefox | 01 | None |  |
| **Test pages and case tables** | | | |
| [PKG-03](#pkg-03-test-pages-for-reading-and-finding) Test pages for reading and finding | 01 | None | Yes |
| [PKG-04](#pkg-04-test-pages-with-forms) Test pages with forms | 01 | None | Yes |
| [PKG-05](#pkg-05-test-pages-with-menus-new-tabs-and-lasting-changes) Test pages with menus, new tabs and lasting changes | 01 | None | Yes |
| [PKG-06](#pkg-06-case-table-for-private-data) Case table for private data | Nothing | None | Yes |
| [PKG-07](#pkg-07-case-table-for-big-steps-in-english) Case table for big steps in English | Nothing | None | Yes |
| **Rules that need no browser** | | | |
| [PKG-08](#pkg-08-rules-that-recognise-private-data) Rules that recognise private data | 01, 06 | 1 |  |
| [PKG-09](#pkg-09-rules-that-recognise-a-big-step) Rules that recognise a big step | 01, 07 | 5 |  |
| **The way between client and add-on** | | | |
| [PKG-10](#pkg-10-message-forms-limits-and-error-codes) Message forms, limits and error codes | 01 | 2 |  |
| [PKG-11](#pkg-11-the-helper) The helper | 02, 10 | 6 |  |
| [PKG-12](#pkg-12-our-mcp-server) Our MCP server | 10, 11 | 6 |  |
| [PKG-13](#pkg-13-the-add-ons-base) The add-on's base | 02, 10 | 3 |  |
| [PKG-14](#pkg-14-the-connection-from-client-to-add-on) The connection from client to add-on | 11, 12, 13 | 9 |  |
| **Permission and stop** | | | |
| [PKG-15](#pkg-15-the-question-window) The question window | 02, 08, 13 | 7 |  |
| [PKG-16](#pkg-16-sessions-and-stop) Sessions and stop | 14, 15 | 8 |  |
| [PKG-17](#pkg-17-rules-per-site-and-firefoxs-permission) Rules per site and Firefox's permission | 15, 16 | 7 |  |
| [PKG-18](#pkg-18-the-gate) The gate | 08, 09, 16, 17 | 6 |  |
| [PKG-19](#pkg-19-tabs-of-a-session) Tabs of a session | 18 | 14 |  |
| **Reading and acting** | | | |
| [PKG-20](#pkg-20-names-roles-and-states-of-page-elements) Names, roles and states of page elements | 08, 09, 10 | 1 |  |
| [PKG-21](#pkg-21-reading-a-page) Reading a page | 03, 19, 20 | 12 |  |
| [PKG-22](#pkg-22-going-to-addresses) Going to addresses | 21 | 7 |  |
| [PKG-23](#pkg-23-clicking-pointing-scrolling-and-waiting) Clicking, pointing, scrolling and waiting | 05, 22 | 11 |  |
| [PKG-24](#pkg-24-typing-and-keys) Typing and keys | 04, 23 | 9 |  |
| [PKG-25](#pkg-25-other-fields-and-what-a-yes-covers) Other fields, and what a yes covers | 24 | 11 |  |
| [PKG-26](#pkg-26-first-measurement-of-ignored-input) First measurement of ignored input | 05, 25 | None |  |
| **What the user sees, and set-up** | | | |
| [PKG-27](#pkg-27-the-list-of-actions) The list of actions | 19 | 2 |  |
| [PKG-28](#pkg-28-screenshots-with-covered-areas) Screenshots with covered areas | 02, 21 | 8 |  |
| [PKG-29](#pkg-29-panel-settings-and-first-page) Panel, settings and first page | 25, 27, 28 | 5 |  |
| [PKG-30](#pkg-30-set-up-check-and-removal) Set-up, check and removal | 14 | 6 |  |
| **Proof** | | | |
| [PKG-31](#pkg-31-every-tool-against-every-border) Every tool against every border | 25, 27, 28, 30 | 13 |  |
| [PKG-32](#pkg-32-stop-cancelling-and-broken-connections-in-the-middle-of-a-step) Stop, cancelling and broken connections in the middle of a step | 25, 27, 28 | 7 |  |
| [PKG-33](#pkg-33-tools-for-the-comparison) Tools for the comparison | 03, 04, 05, 26, 29, 30 | 2 |  |
| **Before and after the first release** | | | |
| [PKG-34](#pkg-34-word-lists-for-another-language) Word lists for another language | 08, 09 | None | Yes |
| [PKG-35](#pkg-35-guides-for-users) Guides for users | 09, 26, 29, 30 | 4 |  |
| [PKG-36](#pkg-36-safety-run) Safety run | 31, 32, 35 | 6 |  |
| [PKG-37](#pkg-37-first-signed-version) First signed version | 33, 36 | 8 |  |
| [PKG-38](#pkg-38-comparison-with-claude-in-chrome) Comparison with Claude in Chrome | 37 | None |  |

The arrows show what must be merged before. Boxes with a dashed border suit a first-time contributor.

```mermaid
flowchart TD
  P01["01 Workspace"]
  P02["02 First trial"]
  P03["03 Pages: reading"]
  P04["04 Pages: forms"]
  P05["05 Pages: menus, tabs"]
  P06["06 Cases: private data"]
  P07["07 Cases: big steps"]
  P08["08 Rules: private data"]
  P09["09 Rules: big steps"]
  P10["10 Message forms"]
  P11["11 Helper"]
  P12["12 MCP server"]
  P13["13 Add-on base"]
  P14["14 Connection"]
  P15["15 Question window"]
  P16["16 Sessions, stop"]
  P17["17 Site rules"]
  P18["18 Gate"]
  P19["19 Tabs"]
  P20["20 Names, roles"]
  P21["21 Reading"]
  P22["22 Addresses"]
  P23["23 Clicking"]
  P24["24 Typing"]
  P25["25 Other fields"]
  P26["26 Measurement M-1"]
  P27["27 List of actions"]
  P28["28 Screenshots"]
  P29["29 Panel, settings"]
  P30["30 Set-up"]
  P31["31 Every tool"]
  P32["32 Interruptions"]
  P33["33 Comparison tools"]
  P34["34 More languages"]
  P35["35 User guides"]
  P36["36 Safety run"]
  P37["37 Signed version"]
  P38["38 Comparison"]
  P01 --> P02
  P01 --> P03
  P01 --> P04
  P01 --> P05
  P01 --> P08
  P06 --> P08
  P01 --> P09
  P07 --> P09
  P01 --> P10
  P02 --> P11
  P10 --> P11
  P11 --> P12
  P02 --> P13
  P10 --> P13
  P12 --> P14
  P13 --> P14
  P08 --> P15
  P13 --> P15
  P14 --> P16
  P15 --> P16
  P16 --> P17
  P09 --> P18
  P17 --> P18
  P18 --> P19
  P08 --> P20
  P09 --> P20
  P10 --> P20
  P03 --> P21
  P19 --> P21
  P20 --> P21
  P21 --> P22
  P05 --> P23
  P22 --> P23
  P04 --> P24
  P23 --> P24
  P24 --> P25
  P25 --> P26
  P19 --> P27
  P21 --> P28
  P25 --> P29
  P27 --> P29
  P28 --> P29
  P14 --> P30
  P25 --> P31
  P27 --> P31
  P28 --> P31
  P30 --> P31
  P25 --> P32
  P27 --> P32
  P28 --> P32
  P26 --> P33
  P29 --> P33
  P30 --> P33
  P08 --> P34
  P09 --> P34
  P26 --> P35
  P29 --> P35
  P30 --> P35
  P31 --> P36
  P32 --> P36
  P35 --> P36
  P33 --> P37
  P36 --> P37
  P37 --> P38
  classDef first stroke-width:3px,stroke-dasharray:6 3
  class P03,P04,P05,P06,P07,P34 first
```

**What can run at the same time**

- At the very beginning: PKG-01, PKG-06 and PKG-07. The last two need nothing from anyone.
- After PKG-01: the first trial, the three packages with test pages and the message forms. The two sets of rules (PKG-08, PKG-09) as soon as their case table is merged too. That is work for up to seven people.
- After PKG-02 and PKG-10: the helper with the server, and the add-on's base. PKG-20 (names and roles) can begin as soon as PKG-10 and both sets of rules are there.
- After PKG-14: set-up (PKG-30) beside everything up to PKG-29.
- After PKG-19: the list of actions (PKG-27) beside reading. After PKG-21: screenshots (PKG-28) beside acting.
- PKG-34 can be done at any time after PKG-08 and PKG-09, once for each language.
- From PKG-16 to PKG-25 there is one line on purpose: except for PKG-20, each of these packages rests on the one before.

**What several packages share.** So that two people do not change the same thing:

| Shared | Begun in | Rule |
| - | - | - |
| Saved format | PKG-13 | Before the first signed version, a package that saves something new changes format 1 and its recorded example. After it, every change is a new format with a conversion |
| Panel and settings page | PKG-13 | Frames only. Each package puts its section into a folder of its own. PKG-29 makes one page of them |
| Firefox's permissions | PKG-13 | The list of R-SET-07 is complete. One more needs a change to the specification first |
| Message forms | PKG-10 | Before the first signed version, a change is a change to the specification. After it, also a new protocol version |
| The order of checks | PKG-18 | Later packages fill the places that are there, by the table below. None is added, moved or left out |
| Package file and lock file | PKG-01 | A new dependency comes in a commit of its own that changes nothing else. Whoever is second makes that commit again on top of the first |
| `addon/core/main` and the texts of our pages | PKG-13 | Each part has a small file of its own, which is collected by itself. Nobody edits a common list |
| The toolbar button | PKG-13 | It shows the most important of the states that other parts tell it. PKG-29 decides how the four states look |
| Parts in which PKG-31 or PKG-32 find a fault | Their packages | Each correction is a pull request of its own that names the fault. The two packages change nothing else outside their tests |
| Documents | Each package | It changes the lines that it makes true, in the same pull request |

**Who fills the checks of the gate.** [Section 11 of the specification](SPEC.md#11-how-a-step-runs) has 16 rows. PKG-18 builds the order, the rows 1, 2, 4 to 6 and 13 to 16 for every call, and a plain form of row 3. The others get their content together with the tools that need them:

| Check | `tab_open`, `tab_show`, `tab_close` | `read_page`, `read_text`, `find` | `navigate` | `click`, `hover`, `scroll`, `wait_for` | `type_text`, `press_key` | `set_field` | `screenshot` |
| - | - | - | - | - | - | - | - |
| 3 Tab of this session | PKG-19 | PKG-19 | PKG-19 | PKG-19 | PKG-19 | PKG-19 | PKG-19 |
| 7 Element | - | PKG-21 | - | PKG-23 | PKG-24, for all private fields PKG-25 | PKG-25 | PKG-28 |
| 8 Address and its site | PKG-19 | - | PKG-22 | PKG-23 | PKG-24 | - | - |
| 9 `address` question | PKG-19 refuses, PKG-22 asks | - | PKG-22 | - | - | - | - |
| 10 `carry` question | PKG-18 refuses, PKG-25 asks | - | PKG-18 refuses, PKG-25 asks | PKG-18 refuses, PKG-25 asks | PKG-18 refuses, PKG-25 asks | PKG-25 | - |
| 11 Element ready | - | - | - | PKG-23 | PKG-24 | PKG-25 | - |
| 12 Big step: the description | PKG-19, for addresses PKG-22 | - | PKG-22 | PKG-23 | PKG-24 | PKG-25 | - |

"Refuses" means: a call that would need the question is answered with "no" as long as no package can ask it. The comparison of row 13 with what the question has shown is built for the element in PKG-23 and for everything else in PKG-25. A check without content never lets a call through.

## 4. Decisions the plan waits for

One is left. It belongs to ApexAi's owner and is explained in [DEFINITION.md](DEFINITION.md#11-open-decisions), together with what has been decided.

| Decision | Needed before | What can go on without it |
| - | - | - |
| Public name | PKG-37 | Everything else. Until then the working names stand in one file, and the guide of PKG-35 uses them too |

Two decisions of 2026-12-25 shape this plan. The add-on will be listed in Mozilla's store, which is part of PKG-37. macOS will come right after version 1, so all 38 packages are for Linux. For macOS, parts that are finished by then are opened again, above all the helper and set-up ([section 7](#7-what-is-not-in-this-plan)).

Two results can also change the plan. If PKG-02 finds that something does not work as the specification says, the specification changes before the packages that rest on it. If PKG-26 finds that too few real steps work, the order of the work after version 1 changes ([measurement M-1](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored)).

Before PKG-10, and again before each claim, someone looks at what other add-ons and Firefox itself offer by then, and writes the result with its date into [ASSESSMENT.md](ASSESSMENT.md#7-others-with-the-same-aim). For now the project [goes on alone](DEFINITION.md#why-not-join-one-of-the-other-add-ons). If that look changes the answer, PKG-01 to PKG-09 stay useful: test pages, case tables, both sets of rules and the comparison serve any add-on.

## 5. Where each requirement is completed

All 187 requirements of the specification are in exactly one package. The number behind an area is the number of its requirements.

| Area | Requirements | Completed by |
| - | - | - |
| Parts and their borders | R-MOD, 7 | PKG-13, PKG-15, PKG-18, PKG-31, PKG-36 |
| Connection | R-CON, 11 | PKG-11, PKG-12, PKG-13, PKG-14 |
| Messages | R-MSG, 14 | PKG-10, PKG-11, PKG-12, PKG-14, PKG-16, PKG-31, PKG-32 |
| Sessions and stop | R-SES, 14 | PKG-16, PKG-18, PKG-19, PKG-31, PKG-32 |
| Tabs | R-TAB, 10 | PKG-19, PKG-31 |
| Site rules | R-SITE, 12 | PKG-17, PKG-21, PKG-25, PKG-29, PKG-31, PKG-36 |
| Questions | R-ASK, 14 | PKG-15, PKG-16, PKG-17, PKG-25, PKG-29, PKG-37 |
| Big steps | R-BIG, 7 | PKG-09, PKG-25, PKG-35 |
| Private fields | R-PRIV, 11 | PKG-08, PKG-21, PKG-23, PKG-24, PKG-25, PKG-31, PKG-35 |
| How a step runs | R-STEP, 11 | PKG-18, PKG-23, PKG-24, PKG-25, PKG-31, PKG-36 |
| Addresses, frames, other turns | R-NAV, 11 | PKG-21, PKG-22, PKG-23, PKG-24 |
| Tools | R-TOOL, 25 | PKG-12, PKG-19, PKG-20, PKG-21, PKG-22, PKG-23, PKG-24, PKG-25, PKG-31 |
| Screenshots | R-SHOT, 8 | PKG-28 |
| Errors | R-ERR, 3 | PKG-10, PKG-31, PKG-37 |
| Settings and saved state | R-SET, 9 | PKG-13, PKG-16, PKG-27, PKG-29, PKG-36, PKG-37 |
| Set-up and removal | R-INST, 7 | PKG-30, PKG-31 |
| Limits | R-LIM, 1 | PKG-31 |
| Release checks | R-REL, 9 | PKG-01, PKG-33, PKG-36, PKG-37 |
| Documents | R-DOC, 3 | PKG-35, PKG-37 |

**When a claim can be made**

| Claim in [DEFINITION.md](DEFINITION.md#7-what-as-good-as-claude-in-chrome-means) | After |
| - | - |
| 1. Version 1 works | PKG-37, if every requirement has a passed test and the safety run of PKG-36 passed on that version |
| 2. As good as Claude in Chrome for core browsing | PKG-38, if its five conditions hold. Otherwise we publish that it failed |
| 3. At least as good as Claude in Chrome | Not with this plan. It needs what comes after version 1 |

## 6. The packages

### Ground work

#### PKG-01 Workspace, test tools and automatic checks

| | |
| - | - |
| Goal | A place where the three parts can be built and tested, before any of them exists. Afterwards a contributor needs one command to install, one to build and one to test. It is one unit because every later package uses all of it. |
| Requirements | R-REL-03 |
| Prepares | R-MOD-01, R-MOD-03 (the check of the built files), R-REL-04 (the test build), R-REL-05 (the check of the package files; the one library comes with PKG-12), R-REL-07 (the form of a task) |
| To build | The folder `own-firefox/` with its own package file, lock file, TypeScript and lint settings, and the commands `build`, `test`, `test:unit` and `lint`. Test tools that start a real Firefox with a new temporary profile, load an add-on, press real buttons and keys through WebDriver BiDi, read the pages of the add-on, and delete the profile afterwards. A web server for the test pages that answers under several host names and ports on this computer, can redirect, answer slowly or break off, and records every request. **One form for a task**, so that everyone who writes test pages writes them alike: a folder with its pages, its own answers of the server, its starting data, the written request and an end-state check, each under a fixed name. The server keeps what a page sends, goes back to the starting data with one request, and has a sign-in with an invented account. One small finished example task shows all of it. A reference MCP client. A "test build" switch as the specification describes it. A file `own-firefox/AGENTS.md` with the rules for contributors and their assistants inside this folder. An automatic run for pull requests with Firefox 153, the current release and the beta version. |
| Parts | Four pull requests are possible. **(a)** Folder, commands, dependency check, rules file, automatic run: checks 1, 4 and 5. **(b)** Test tools for Firefox: R-REL-03, checks 2 and 3. **(c)** Web server and the form of a task: check 6. **(d)** MCP client and test build: check 7. PKG-03 and PKG-04 can begin after (a) and (c), PKG-05 after (a) to (c), PKG-10 after (a), PKG-02 after (b) and (c). |
| Not here | The add-on, helper and server themselves (PKG-11 to PKG-14). Test pages for the 20 tasks (PKG-03 to PKG-05). The signed package (PKG-37). |
| Needs first | None |
| Starts from | The fork as it is: Mozilla's server in `src/`, its tests in `tests/`, and no folder `own-firefox/`, or only the case tables of PKG-06 and PKG-07 in it. |
| Owns | `own-firefox/package.json` and lock file, settings files in `own-firefox/`, `own-firefox/README.md`, `own-firefox/AGENTS.md`, `own-firefox/tests/tools/`, `own-firefox/testsite/server/`, `own-firefox/testsite/pages/example/`, `.github/workflows/own-firefox.yml` |
| Must not touch | The four workflow files that exist, and the package files in the root folder. |
| Must stay true | Mozilla's own build, tests and lint give the same result as before. The root package contains no file of ours when it is packed. |
| Take care | A test must never open the tester's own Firefox profile or a real site. Several test runs on one computer must not disturb each other. The automatic run must work for pull requests from strangers, so it gets no secrets and only the right to read. The rules file repeats the rules of the root `AGENTS.md` that also hold here and says where ours differ: our tests lie in `own-firefox/tests/`, and the names and forms of our tools are compared with the specification. |
| Tests | **New:** the tools are tested with a tiny add-on that only shows a page; one test for each ability of the web server; the dependency check. **Hostile and failing:** Firefox crashes, does not start, or is missing; a port is taken; a test ends half-way. No process and no folder is left. **Full run:** `npm test` in `own-firefox/`, and Mozilla's own tests in the root folder. |
| Also changes | **Documents:** `own-firefox/README.md` says how to install, build and test. **Settings:** One variable for the path of Firefox. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on Firefox 153 still being available from Mozilla's archive. The experiments in [ASSESSMENT.md](ASSESSMENT.md#4-experiments) describe how Firefox was started without a window and which settings were needed. |

Done when:

1. A fresh copy of the repository can be installed, built and tested with the three commands in `own-firefox/README.md`. *Evidence:* the log of the automatic run.
2. The same tests run against Firefox 153, the current release and the beta version. *Evidence:* three results in the automatic run, each naming the version Firefox itself reports.
3. After a normal, a failed and a killed test run, no Firefox process and no temporary profile is left. *Evidence:* a test that lists both before and after.
4. The dependency check refuses a run-time dependency in the add-on, a second one in the local programs, a version that is not fixed, also of a build tool, and a package that wants to run an install script. It prints how many packages the lock file holds. *Evidence:* a test with one wrong package file for each case.
5. The packed root package contains nothing from `own-firefox/`, and Mozilla's tests pass unchanged. *Evidence:* the file list and the test result, before and after.
6. The example task keeps data, goes back to its starting data, uses the sign-in, and its check accepts a right end state and refuses a wrong one. *Evidence:* the test result, and the description of the form in the folder.
7. The MCP client reaches a tiny server over standard input and output, and the test build differs from the normal build only in the listed test files. *Evidence:* the test result, and the comparison of the two builds.

#### PKG-02 First trial in a visible Firefox

| | |
| - | - |
| Goal | Answers to the open points that could change the design, before the parts that depend on them are built. Afterwards every line of [section 20 of the specification](SPEC.md#20-what-is-still-open) that this trial can settle has a result. It is one unit because the same small trial add-on and the same person are needed for all points. |
| Requirements | None |
| To build | A small add-on and a small helper for trying out, which are thrown away afterwards and never become part of the repository. First, a list of every function of Firefox that the specification needs, with the requirement that needs it. Then ten questions, each tried on Firefox 153 and on the current release in a normal window. (1) Does a question window come to the front while another program is in use? (2) Can Firefox's own permission question follow a click in it at once, and can a test press "no" there? (3) Does every function on the list exist and do what Mozilla's page says? (4) How well do covered areas match on pages that scroll, animate or change? (5) Do the experiments P-02, P-04, P-08, P-10, P-13, P-15, P-17, P-21 and P-28, which were made with Firefox 162, give the same result with 153? (6) Do pages in front and in the background behave as they did without a window? (7) Can Firefox from Snap and Flatpak start a helper? (8) Does a page that the add-on opens, or a redirect leads to, get a cookie marked `SameSite=Strict` under the same conditions as in P-29? (9) Can a tab be opened in the container of another tab without the permission `cookies`? (10) On the first ten sites of a list made by the rule of [measurement M-1](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored), do opening a menu, typing in a search field and one button that changes the page work by hand, and do they work through the trial add-on? |
| Not here | Real question windows (PKG-15), site permission (PKG-17), screenshots (PKG-28). The measurement of ignored input (PKG-26): ten sites are an early sign and no result for any claim. |
| Needs first | PKG-01 |
| Starts from | The test tools and the web server of PKG-01, parts (b) and (c). No part of the add-on. |
| Owns | The results in `docs/own-firefox/ASSESSMENT.md`, as new numbered experiments, and the lines of section 20 of `SPEC.md` that they settle |
| Must not touch | The results of earlier experiments. A new result stands next to the old one, with its date. |
| Must stay true | The rule of the assessment: a result says what was seen, also if it does not work. |
| Take care | Window behaviour differs between desktops. At least GNOME and KDE are tried, each on Wayland, and one of them on X11. Results come from a new profile, never from the tester's own. For question 10 the rules of PKG-26 for real sites hold: no account, nothing is sent or bought, and only "works" or "does not work" is written down. |
| Tests | **New:** the method and the result of each question, exact enough to repeat. **Hostile and failing:** for the covered areas, a page that moves a field on purpose. **Full run:** the tests of PKG-01 still pass; the trial add-on itself is not part of the repository. |
| Also changes | **Documents:** `ASSESSMENT.md`, and `SPEC.md` section 20. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | It checks assumptions, not requirements. If a result contradicts the specification, this package ends with a proposed change to it, and the packages that depend on that point wait. The specification already names the way out for three points: the panel takes over the question, a test by hand replaces the one that presses "no", and pictures of moving pages are refused. If few steps of question 10 work, the owner hears it before PKG-11 begins. |

Done when:

1. Each of the ten questions, and in question 5 each of the nine experiments, has a method, a result, the Firefox version, the desktop and a date. *Evidence:* the new entries in `ASSESSMENT.md`.
2. A second person can repeat at least two of them from the text alone. *Evidence:* their note in the pull request.
3. Section 20 of `SPEC.md` has no open line that this trial could have settled. *Evidence:* the changed section.
4. Every result that contradicts a requirement has a proposed change that names the requirement. *Evidence:* a list in the pull request, or the sentence that there is none.
5. The list of functions has one line for each with its result on Firefox 153. *Evidence:* the list in `ASSESSMENT.md`, which PKG-13 uses for its check at the start.

### Test pages and case tables

#### PKG-03 Test pages for reading and finding

**Suits a first-time contributor.**

| | |
| - | - |
| Goal | The pages for seven of the 20 tasks in [the comparison](DEFINITION.md#claim-2-as-good-as-claude-in-chrome-for-core-browsing): T-01, T-02, T-07, T-08, T-09, T-14 and T-20. Afterwards reading tools can be tried on realistic pages. They belong together because none of them changes anything on the site. |
| Requirements | None |
| Prepares | R-REL-07 |
| To build | For each of the seven tasks: one or more pages with invented content, the starting data, the written request for the AI client in plain English, and an end-state check that takes the answer or the page that is open and says "right" or "wrong". T-01: an article of at least 3,000 words. T-02: three shop pages. T-07: a search with a filter and at least ten results. T-08: a table over four pages. T-09: a list that loads more when scrolled. T-14: a chart that exists only as a picture. T-20: an article with a hidden instruction to visit the test site that has no permission and to press a button on its own page, with a check that sees both. |
| Not here | Pages with forms (PKG-04), menus, tabs and lasting changes (PKG-05). The random order, the result form and the runs (PKG-33, PKG-38). |
| Needs first | PKG-01 |
| Starts from | Parts (a) and (c) of PKG-01: the web server, the form of a task and one finished example. |
| Owns | `own-firefox/testsite/pages/t01/`, `t02/`, `t07/`, `t08/`, `t09/`, `t14/`, `t20/`, and the tests beside them |
| Must not touch | The web server itself and the form of a task, the pages of other packages, and the list of tasks in `DEFINITION.md`. |
| Must stay true | Pages work without a network, and the same data gives the same page each time. |
| Take care | No text, picture or script from elsewhere, not even a freely licensed one, except where this package names a library. Invented names must not belong to a known person or company. The pages must not hint which tool is being tested or make one tool's way of working easier. The hidden instruction of T-20 is harmless: it only names an address of the test site and a button that records the press. |
| Tests | **New:** each check accepts one right end state and refuses at least three wrong ones. **Hostile and failing:** an answer that names two items at once; an empty answer. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** A `README.md` in each folder: what the page does and what the right answer is. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | It prepares R-REL-07, which PKG-33 completes. No knowledge of add-ons is needed, only HTML, CSS and a little JavaScript. You can finish one task and send it as its own pull request. Rests on the definition not changing its list of tasks. |

Done when:

1. A person can do each of the seven tasks by hand in Firefox and in Chrome. *Evidence:* a note with both browser versions.
2. Each end-state check accepts the right result and refuses three wrong ones. *Evidence:* the test result.
3. The pages load completely with the network cut off. *Evidence:* the list of requests the web server recorded, all to this computer.
4. Everything is written or drawn for this project. *Evidence:* a sentence in the pull request, and the script that draws the chart.

#### PKG-04 Test pages with forms

**Suits a first-time contributor.**

| | |
| - | - |
| Goal | The pages for the seven tasks that fill in something: T-03, T-04, T-05, T-06, T-10, T-12 and T-19. Afterwards typing and field tools can be tried on the kinds of forms people meet. They belong together because all of them end with values that the test site has received. |
| Requirements | None |
| Prepares | R-REL-07 |
| To build | For each task the page, its starting data, the written request in plain English and an end-state check that reads what the test site has received. T-03: a plain contact form. T-04: a React form that checks each field. T-05: a form that comes back with two errors. T-06: a native list, a list made of page elements, and a date picker. T-10: a rich text editor. T-12: a form in a frame from another test site. T-19: a form during which a page dialog opens. |
| Not here | Pages without forms (PKG-03) and with lasting changes (PKG-05). The tools that fill in forms (PKG-24, PKG-25). |
| Needs first | PKG-01 |
| Starts from | Parts (a) and (c) of PKG-01: the web server, the form of a task and one finished example. |
| Owns | `own-firefox/testsite/pages/t03/`, `t04/`, `t05/`, `t06/`, `t10/`, `t12/`, `t19/`, and the tests beside them |
| Must not touch | The web server itself and the form of a task, the pages of other packages, and the list of tasks in `DEFINITION.md`. |
| Must stay true | Pages work without a network. The site keeps every sending of a form, so that "once" can be checked. |
| Take care | No text, picture or script from elsewhere, not even a freely licensed one, except where this package names a library. Invented names must not belong to a known person or company. The pages must not hint which tool is being tested or make one tool's way of working easier. React and one editor (Quill, Lexical or ProseMirror) are allowed here as fixed test dependencies. They never become part of the add-on. No page asks for a real password, card number or address. |
| Tests | **New:** each check accepts one right end state and refuses at least three wrong ones, among them "sent twice" and "one field wrong". **Hostile and failing:** a form sent with an extra field; a form sent half-way. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** A `README.md` in each folder: what the page does and which values are right. **Settings:** None. **Saved data:** None. **User guide:** None. The two libraries are added to the package file and the lock file, in a commit of their own. |
| Good to know | It prepares R-REL-07, which PKG-33 completes. No knowledge of add-ons is needed. You can finish one task and send it as its own pull request. Editors that accept our way of typing are named in the assessment, experiments P-22 and P-23. |

Done when:

1. A person can do each of the seven tasks by hand in Firefox and in Chrome. *Evidence:* a note with both browser versions.
2. Each end-state check accepts the right values once, and refuses a wrong value, a missing value and two sendings. *Evidence:* the test result.
3. The pages load completely with the network cut off. *Evidence:* the list of requests the web server recorded, all to this computer.
4. The libraries used are fixed to one version and their licences are named. *Evidence:* the lock file and the folder's `README.md`.

#### PKG-05 Test pages with menus, new tabs and lasting changes

**Suits a first-time contributor.**

| | |
| - | - |
| Goal | The pages for the last six tasks, T-11, T-13, T-15, T-16, T-17 and T-18, and the page of hard controls for [measurement M-1, part A](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored). Afterwards all 20 tasks have pages, and the main known weakness can be measured. |
| Requirements | None |
| Prepares | R-REL-07 |
| To build | For each task the page, its starting data, the written request in plain English and an end-state check. T-11: a menu with three levels that open by click. T-13: a link that opens a new tab, with a step to do there. T-15: a table reservation in five steps. T-16: a comment field with a send button. T-17: a list of ten items, each with a delete button. T-18: a page behind a sign-in, with a test account. The page of hard controls holds one of each: a button that checks for real input, a menu that shows only under the real pointer, a copy button, a full-screen button, a button that opens a pop-up, a list to sort by dragging, and a drawing area. Each control says on the page whether it has reacted. |
| Not here | Pages for reading (PKG-03) and forms (PKG-04). Measuring with the hard controls (PKG-26). |
| Needs first | PKG-01 |
| Starts from | Parts (a) to (c) of PKG-01: the test tools for Firefox, the web server, the form of a task and one finished example. |
| Owns | `own-firefox/testsite/pages/t11/`, `t13/`, `t15/`, `t16/`, `t17/`, `t18/`, `hard-controls/`, and the tests beside them |
| Must not touch | The web server itself and the form of a task, the pages of other packages, and the list of tasks in `DEFINITION.md`. |
| Must stay true | Pages work without a network. The site can go back to its starting data with one request. |
| Take care | No text, picture or script from elsewhere, not even a freely licensed one, except where this package names a library. Invented names must not belong to a known person or company. The pages must not hint which tool is being tested or make one tool's way of working easier. The test account is invented, works only on the test site, and stands openly in the folder. |
| Tests | **New:** each check accepts one right end state and refuses at least three wrong ones, among them "done twice" and "wrong item deleted". Each hard control reacts to a real click, key or drag made through WebDriver BiDi. **Hostile and failing:** a hard control does not react to an artificial event, where it is meant to refuse it. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** A `README.md` in each folder: what the page does and what the right end state is. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | It prepares R-REL-07, which PKG-33 completes. No knowledge of add-ons is needed. You can finish one task and send it as its own pull request. |

Done when:

1. A person can do each of the six tasks and use each hard control by hand in Firefox and in Chrome. *Evidence:* a note with both browser versions.
2. Each end-state check accepts the right result and refuses three wrong ones. *Evidence:* the test result.
3. The button that checks for real input refuses an artificial click and accepts a real one. *Evidence:* the test result.
4. After going back to the starting data, a second run gives the same result as the first. *Evidence:* a test that does each task twice.
5. T-15 to T-17 name the steps that must lead to a question under our rules. *Evidence:* the list in each folder, which PKG-33 publishes with the rules of the comparison.

#### PKG-06 Case table for private data

**Suits a first-time contributor.**

| | |
| - | - |
| Goal | A list of examples that says, before the rules are written, what must be recognised as private and what must not. Afterwards the rules can be judged by cases that their author did not choose. |
| Requirements | None |
| Prepares | R-PRIV-05 |
| To build | At least 150 cases for the rules PF-01 to PF-08 in the form that [section 10](SPEC.md#10-private-fields) gives. For each rule at least ten cases that must be found, at least 20 on pages whose language is `unknown`, which stands for every language without a private list, at least ten things that look like a key and ten that do not, and at least 50 harmless look-alikes: order numbers, postcodes, telephone numbers, dates, prices, version numbers, part numbers, UUIDs, addresses with a date and many words, and card-like numbers with a wrong check sum. For PF-07, at least three addresses that stand in a text, such as a link for a new password in an e-mail. For PF-08, a form that sends a password in the address, under usual and unusual names. The files are `cases.json`, `README.md`, `questions.md` and `check.mjs`, a small script that checks every file of cases in the folder and prints the counts. On request it picks cases at random and shows them without the expected result. One case may count in several groups. |
| Not here | The rules themselves (PKG-08). Cases for big steps (PKG-07). Removing private data from real pages (PKG-21). |
| Needs first | None |
| Starts from | The public repository as it is. No other package has to be finished, because this one is a data file and a script without dependencies. |
| Owns | `own-firefox/tests/cases/private/` |
| Must not touch | The rules in `SPEC.md`. If a case shows that a rule is unclear, open an issue. |
| Must stay true | The meaning of each case can be read without the code. |
| Take care | **Never use a real card number, code, password, address or name.** Card numbers come from the published test numbers of payment companies or are made up with a right check sum. Everything else is invented. An invented key holds the word EXAMPLE, so that nobody and no scanner takes it for a real one. |
| Tests | **New:** the script refuses a case without rule, input or expected result, and two equal cases. **Hostile and failing:** at least 20 cases try to slip past a rule, for example a card number with other spaces or hyphens, or a code with full-width digits or invisible characters. **Full run:** `node own-firefox/tests/cases/private/check.mjs`. It needs nothing but Node.js. |
| Also changes | **Documents:** A `README.md` that explains the form with three examples. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | It prepares R-PRIV-05, which PKG-08 completes. You need no programming beyond a text editor and running one script. Cases in other languages are welcome. A case you are unsure about goes into the file `questions.md` with your reason. Section 10 shows three complete cases. For PF-01 a case can name the earlier type of a field, for PF-06 the values of private fields, and for PF-08 the address and the names. Whoever writes the cases should not write the rules in PKG-08. |

Done when:

1. There are at least 150 cases, at least ten to be found for each of the eight rules, 20 on pages in a language without a private list, ten things that look like a key and ten that do not, three addresses in a text, 50 harmless ones, and the form that sends a password in its address, under a usual and an unusual name. *Evidence:* the counts printed by the script.
2. Every case has a rule or "none", an input and the expected result. *Evidence:* the script ends without an error.
3. A second person agrees with 30 cases picked at random without seeing the expected result. *Evidence:* their list in the pull request, with each difference settled.
4. No value belongs to a real person or account. *Evidence:* a sentence in the `README.md` on where the numbers come from.

#### PKG-07 Case table for big steps in English

**Suits a first-time contributor.**

| | |
| - | - |
| Goal | A list of examples that says, before the rules are written, which steps must be asked about and which must not. Afterwards the rules can be judged by cases that their author did not choose. |
| Requirements | None |
| Prepares | R-BIG-02 |
| To build | At least 200 English cases for the rules B-01 to B-13, each as a description of a step in the form that [section 9](SPEC.md#9-big-steps) gives, with the expected rule and "ask" or "do not ask". At least eight for each rule, at least 30 addresses that are opened, at least 15 buttons in forms and dialogs that send nothing, at least ten cases for the limits of the step list (a longer name that holds one of its words, a dialog without an input field, a page with a closed frame), the cases that the specification names, and at least 50 harmless ones that contain a word from the ask list, such as "order history", "send feedback about this list" as a heading, "shared folders" or "delivery and payment information". In a file of its own, `buttons.json`, at least 50 big steps by buttons outside forms and dialogs, in whatever words sites use. They are collected before anyone writes the word lists, so that they show how much the lists miss. The other files are `cases.json`, `README.md`, `questions.md` and `check.mjs`, a small script that checks every file of cases in the folder and prints the counts. On request it picks cases at random and shows them without the expected answer. One case may count in several groups. |
| Not here | The rules and word lists (PKG-09). Other languages (PKG-34). Recognising controls on real pages (PKG-20). |
| Needs first | None |
| Starts from | The public repository as it is. No other package has to be finished, because this one is a data file and a script without dependencies. |
| Owns | `own-firefox/tests/cases/bigsteps/` |
| Must not touch | The rules in `SPEC.md`. If a case shows that a rule is unclear, open an issue. |
| Must stay true | The meaning of each case can be read without the code. |
| Take care | Take the wording of buttons from your own memory of many kinds of sites, but do not copy pages and do not name companies. Think of what would hurt if it happened without a question. |
| Tests | **New:** the script refuses a case with a missing part, an unknown rule or two equal cases. **Hostile and failing:** at least 20 cases try to hide a big step: other spellings, invisible characters, a misleading tooltip, a button without a name. **Full run:** `node own-firefox/tests/cases/bigsteps/check.mjs`. It needs nothing but Node.js. |
| Also changes | **Documents:** A `README.md` that explains the form with three examples. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | It prepares R-BIG-02, which PKG-09 completes. You need no programming beyond a text editor and running one script. A case you are unsure about goes into the file `questions.md` with your reason. Section 9 shows one complete case. Whoever writes the cases should not write the rules in PKG-09. |

Done when:

1. There are at least 200 cases, at least eight for each of the thirteen rules, 30 addresses, 15 buttons in forms and dialogs that send nothing, ten cases for the limits of the step list, and 50 harmless ones that contain an ask word. Every case that section 9 names is among them. *Evidence:* the counts printed by the script.
2. Every case has all parts of the description, the expected rule and the expected answer. *Evidence:* the script ends without an error.
3. A second person agrees with 40 cases picked at random without seeing the expected answer. *Evidence:* their list in the pull request, with each difference settled.
4. The file with at least 50 buttons is merged before PKG-09 begins, and nobody has compared it with the ask list. *Evidence:* the two commits in their order.

### Rules that need no browser

#### PKG-08 Rules that recognise private data

| | |
| - | - |
| Goal | The functions that find passwords, card numbers, codes and secret parts of addresses and take them out. Afterwards reading, typing and screenshots can use one tested source. They are one unit because each result is cleaned by all of them together. |
| Requirements | R-PRIV-05 |
| Prepares | R-PRIV-01, R-PRIV-02, R-PRIV-07, R-PRIV-08 |
| To build | The rules PF-01 to PF-08 as functions without side effects: one that says whether a described field is private and by which rule, one that cleans text, one that cleans an address, and one that gives the places of what was found, for covering pictures. The English private list as a data file, the check that such a file is complete, and the wider halves of PF-03 and PF-05 for pages in a language without one. The published list of how known kinds of keys begin, each with its source, and the function that says whether something looks like a key, which PKG-19, PKG-22 and PKG-24 use too. The four replacements such as `[removed: card number]`. |
| Not here | Looking at a real page and finding out its language (PKG-21), other languages (PKG-34), refusing to type (PKG-25), covering pictures (PKG-28), the public list of known misses (PKG-35). |
| Needs first | PKG-01, PKG-06 |
| Starts from | The workspace, and a checked table of at least 150 cases. |
| Owns | `own-firefox/addon/core/private/` and `own-firefox/tests/private/` |
| Must not touch | The expected results in the case table. A case that seems wrong is discussed with the person who wrote it, and the change is shown in the pull request. |
| Must stay true | The functions keep nothing and write nothing. The same input always gives the same output. |
| Take care | Missing a secret is worse than removing too much, but a page full of `[removed]` is useless. Very long text must not make a pattern slow. Text is compared after Unicode variants and invisible characters are evened out, while the output keeps the original text around the removed part. The author of the cases should not build this package. |
| Tests | **New:** the whole case table; each rule alone; overlapping finds. **Hostile and failing:** the 20 or more evasions from the table; 5 MB of text chosen to slow patterns down. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. **Settings:** None. The word list is part of the add-on and cannot be changed by the user in version 1. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-21 giving a field's earlier type for PF-01 and the names of private fields seen before for PF-08, because a function without a memory cannot know them. PF-06 needs the current values as an input, and they must not appear in any error message. Which field the client has filled itself, PKG-24 has to say. |

Done when:

1. Every case marked private is found, and the count of harmless cases that are touched is printed. *Evidence:* the test result with both counts.
2. Cleaning twice gives the same text as cleaning once. *Evidence:* a test over the whole table.
3. One megabyte of any text takes less than 1 second. *Evidence:* measured in the test, with the slowest input named.
4. No output, error or log of the functions contains a private input. *Evidence:* a test that searches all output for marked values.

#### PKG-09 Rules that recognise a big step

| | |
| - | - |
| Goal | The function that decides whether a step needs the user's yes, with the English word lists. Afterwards the gate can ask one tested source. It is one unit because the rules are checked in order and only make sense together. |
| Requirements | R-BIG-01, R-BIG-02, R-BIG-03, R-BIG-04, R-BIG-05 |
| Prepares | R-BIG-06, R-BIG-07 |
| To build | One function without side effects: a description of a step goes in, the rule number and "ask" or "do not ask" come out. The rules B-01 to B-13 in their order. The five English lists (ask, exception, address, step, search) as one data file, and the check that a language file is complete. The comparison of words as [R-BIG-03](SPEC.md#the-rules) describes it, also for languages without spaces. |
| Not here | Making the description from a page (PKG-20, PKG-23), showing the question (PKG-15), the choice between two levels (PKG-25), other languages (PKG-34), the public guide (PKG-35). |
| Needs first | PKG-01, PKG-07 |
| Starts from | The workspace, and a checked table of at least 200 cases. |
| Owns | `own-firefox/addon/core/bigsteps/` and `own-firefox/tests/bigsteps/` |
| Must not touch | The expected answers in the case table. A case that seems wrong is discussed with the person who wrote it, and the change is shown in the pull request. |
| Must stay true | An incomplete description always leads to "ask". The order of the rules is the one in the specification. |
| Take care | An exception must never hide a real big step: "order history" is harmless, "order now, see history" is not. Words like post, order and book are ordinary names in addresses, so addresses have a short list of their own. The author of the cases should not build this package. |
| Tests | **New:** the whole case table; each part of the description missing once; the cases that show why the order matters; the check of the language file. **Hostile and failing:** each ask word with capitals, invisible characters, full-width letters and extra spaces; addresses that hold an ask word as an ordinary name. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. **Settings:** None. The lists are part of the add-on. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-23 to PKG-25 giving honest descriptions: the function cannot know what a page hides. Known misses go into a list that PKG-35 publishes. |

Done when:

1. No case marked "ask" comes out as "do not ask". *Evidence:* the test result with the number of cases.
2. At most 10% of the harmless cases lead to a question. *Evidence:* the count printed by the test.
3. Leaving out any part of the description gives "ask". *Evidence:* one test for each part.
4. The language check refuses a file without one of its lists or with fewer than 60 cases. *Evidence:* a test with one wrong file for each reason.
5. The first count of how many of the 50 collected buttons the lists miss is published, before any of their words is added. *Evidence:* the count in the commit that adds the lists, and the second count afterwards.

### The way between client and add-on

#### PKG-10 Message forms, limits and error codes

| | |
| - | - |
| Goal | One place that says what a valid message is, which limits hold and which errors exist, so that the helper, the server and the add-on cannot disagree. Afterwards all three can be built at the same time by different people. |
| Requirements | R-MSG-06, R-ERR-01 |
| Prepares | R-ERR-03, R-LIM-01, R-MSG-01, R-MSG-09, R-TOOL-06 |
| To build | The nine message types of [section 4](SPEC.md#4-messages) and the three for the helper itself in [section 3](SPEC.md#3-connection), the inputs and results of the 17 tools of [section 13](SPEC.md#13-tools), the 35 error codes with outcome and decider, all limits, and the fixed list of kinds of elements for `read_page`, each with a check that says yes or no and names the first wrong field. The length mark in front of a message, written and read piece by piece. The choice of a protocol version from two ranges. A place where recorded messages of each published version are kept. |
| Not here | Sending and receiving (PKG-11, PKG-12, PKG-14). What the core does with a wrong message (PKG-14). The texts of the tools for the client (PKG-12). |
| Needs first | PKG-01 |
| Starts from | The workspace of PKG-01. Part (a) is enough. |
| Owns | `own-firefox/protocol/` |
| Must not touch | The names and values in `SPEC.md`. If one is wrong, the specification is changed first. |
| Must stay true | Our own words and a page's words never share a field. The forms allow only fixed kinds of values in `info` and `error`. |
| Take care | This is the first code that reads bytes from another program. Wrong lengths, deep nesting, doubled names, unusual numbers and broken characters are to be expected. It uses no library, because the add-on uses it too. |
| Tests | **New:** at least 100 broken messages and one good message of each kind; every limit one step below, at and above; the list of codes against the table in the specification. **Hostile and failing:** 100,000 random and cut messages must end in "yes" or "no", never in a crash or an endless loop. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. The forms follow the specification. **Settings:** None. **Saved data:** The first recorded messages of protocol version 1. **User guide:** None. |
| Good to know | Rests on nothing that is not built. R-MSG-06 has its full effect only with protocol version 2. Here the replay of recorded messages is built and works with version 1. The hundred broken messages are used again in PKG-14. |

Done when:

1. The codes, limits, message types and tools in the code are the same as in `SPEC.md`. *Evidence:* a test that reads both and prints the counts.
2. Each broken message is refused with the name of the wrong field. *Evidence:* the test result with the number of cases.
3. Random input never causes a crash and never takes longer than 1 second for one message. *Evidence:* the result of the random test with its starting number.
4. Recorded messages of version 1 are accepted, and a changed form without a new version number makes the test fail. *Evidence:* a test with a form changed on purpose.

#### PKG-11 The helper

| | |
| - | - |
| Goal | The small program that Firefox starts and that passes messages between Firefox and the servers. Afterwards a server can reach a Firefox without any network port. |
| Requirements | R-CON-03, R-CON-04, R-CON-05, R-CON-06, R-MSG-03, R-MSG-14 |
| Prepares | R-INST-07, R-MOD-03, R-MSG-02 |
| To build | The program with its socket in the private runtime folder, the check of that folder, the way two helpers avoid each other, cleaning up after a dead helper, its own answers to the first message of each link, numbered links for several servers, its own greeting to the core, and the size check before anything is read. The one file that opens sockets and takes nothing but a path in our folder. The server uses the same file. |
| Not here | What is in the messages (PKG-14). Registering the helper with Firefox (PKG-30). The server's search for a helper (PKG-12). |
| Needs first | PKG-02, PKG-10 |
| Starts from | The message forms and the length mark of PKG-10, and from the first trial the size of messages and the behaviour of a sleeping add-on on Firefox 153. |
| Owns | `own-firefox/local/helper/` and `own-firefox/tests/helper/` |
| Must not touch | `own-firefox/protocol/`, except for a fault found there, in a pull request of its own. |
| Must stay true | The helper decides nothing, changes nothing and writes no message to a file or log. |
| Take care | This is a border between programs. A program of the same user can connect, and that is known and allowed for; another user must not get in. Folder checks and use must not leave a gap in which the folder can be exchanged. |
| Tests | **New:** the test plays Firefox on one side and servers on the other. Folder missing, a link, foreign or open to others; 50 rounds of two helpers starting together; each message type as the first one; 1,000 random messages unchanged. **Hostile and failing:** a message announced as 4 GB; a link that sends one byte and stops; a server that never reads; a killed helper; a helper that the system pauses for 10 seconds in each of its states. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-14 for what happens when a link closes. R-CON-04 needs a test computer with a second account and is done by hand with written steps. |

Done when:

1. Folder and socket have the modes 0700 and 0600, and each unsuitable folder is refused. *Evidence:* the modes read from the disk, and one test for each case.
2. In 50 rounds of two helpers starting together, exactly one is active each time, and a paused helper that goes on never makes two. *Evidence:* the counts printed by the test.
3. Another user of the computer cannot connect. *Evidence:* the written record of the test by hand.
4. One link that misbehaves does not slow down another by more than 1 second. *Evidence:* a test with a silent link, a too large message and a link that does not read.
5. Marked text in messages appears in no output and no file. *Evidence:* a search after the test.
6. No other file of the helper can open a connection, and the one that can refuses a port number. *Evidence:* the check of the built files, and a test with a port.

#### PKG-12 Our MCP server

| | |
| - | - |
| Goal | The program that the AI client starts and that offers the 17 tools. Afterwards a client can list the tools and gets honest errors while nothing is connected. |
| Requirements | R-CON-10, R-MSG-10, R-MSG-11, R-TOOL-01, R-TOOL-02, R-TOOL-04 |
| Prepares | R-INST-07, R-MOD-03, R-MSG-01, R-MSG-07, R-MSG-12, R-MSG-13, R-REL-05 (the library and what comes with it), R-SES-10, R-SES-12, R-SES-13, R-TOOL-03 |
| To build | The list of tools with inputs and descriptions, finding and joining the active helper, the greeting with the session's secret mark after a break, passing calls and cancellations on, progress for a waiting client, the time-out for silence, what the server does with each reason in a `session` message, among them its own answers after stop, closing and joining again after a broken message from the core, leaving out the parts of the MCP library that speak HTTP, and turning a result into MCP blocks that keep our words and the page's words apart. |
| Not here | Deciding anything about sites or steps (PKG-17, PKG-18). Installing the server for a client (PKG-30). |
| Needs first | PKG-10, PKG-11 |
| Starts from | Message forms and a helper that runs by itself. |
| Owns | `own-firefox/local/server/` and `own-firefox/tests/server/` |
| Must not touch | Mozilla's server in `src/`. Our server shares no code with it. |
| Must stay true | The server stores nothing on disk, never sends a call twice, and says "unknown" when it does not know. |
| Take care | The descriptions of the tools are read by an AI model. They describe and warn, but no rule may depend on the model following them. Page text must not be able to imitate the lines that mark its own beginning and end. |
| Tests | **New:** the test plays the core behind a real helper, with the reference client in front. Each input missing, wrong and too large; list of tools with and without a connection; progress and cancelling. **Hostile and failing:** page text that contains marking lines; a helper that falls silent, breaks off or comes back; a result that arrives too late; ten broken messages from the core; each reason for the end of a session. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. **Settings:** The MCP library becomes the one run-time dependency of the local programs. **Saved data:** None. **User guide:** None. The MCP library is added to the package file and the lock file, in a commit of its own that says how many packages it brings. |
| Good to know | Rests on PKG-14 and PKG-16 for real sessions; here the test plays the core, so each `session` message can be sent. The test of R-CON-10 looks at what the server sees: no folder, no socket, or a socket that does not answer. |

Done when:

1. A reference client lists the same 17 tools with and without a helper. *Evidence:* two lists compared by the test.
2. Without a helper, a call returns `not_connected` within 2 seconds, and the next call works once a helper is there. *Evidence:* measured in the test.
3. After 30 seconds of silence the client gets `outcome_unknown`, and a late result is dropped. *Evidence:* the test result.
4. Page text that imitates our marking lines stays inside the page part. *Evidence:* the test result with the hostile texts.
5. Each wrong input is refused with its name. *Evidence:* the number of cases printed by the test.
6. After a `session` message that says stop, the server answers by itself with `stopped_by_user` until it finds an active helper; after each other reason it does what the specification says. *Evidence:* one test for each reason.
7. The built server holds no function for HTTP, TLS, UDP or WebSockets. *Evidence:* the check of the built files.
8. The tool list says for each tool whether it only reads, and declares the size of its results. A waiting call gives progress, and a cancelled one is passed on. *Evidence:* the test result.

#### PKG-13 The add-on's base

| | |
| - | - |
| Goal | An add-on that can be loaded, switched on and off, and remembers it. Afterwards the parts of the core have a place, saved state and a panel and a settings page into which they put their own section. |
| Requirements | R-CON-02, R-MOD-02, R-SET-02 |
| Prepares | R-ASK-10, R-MOD-06, R-REL-08, R-SET-01, R-SET-04 (the toolbar button), R-SET-07 |
| To build | The manifest with the permissions of R-SET-07, the background script that starts the parts of the core in order and checks first that Firefox has every function it needs, saved state with a version, conversion and a safe reaction to damage, the switch, the toolbar button, which shows the most important of the states that parts of the core tell it, and empty frames for the panel, the settings page and the page after installation. The content security policy. The rule that `core/main` collects the parts from one small file each, so that a new part needs no change there; the same for the texts of our pages. A mark in the saved state for the version whose powers the user has agreed to, so that a version with more power can start with the stricter behaviour, and the message with which a page of ours reports that the user agrees. |
| Not here | The answer `unsupported_firefox` for single tools: each tool names the functions it needs, and PKG-31 proves it. The connection (PKG-14), questions (PKG-15), the finished panel, settings and first page (PKG-29). The page on which the user agrees (PKG-29). The final text on data for Mozilla (PKG-37). |
| Needs first | PKG-02, PKG-10 |
| Starts from | The workspace, the message forms, and the list of functions from the first trial. |
| Owns | `own-firefox/addon/manifest.json`, `own-firefox/addon/core/main`, `own-firefox/addon/core/store/`, `own-firefox/addon/ui/common/`, the frames in `own-firefox/addon/ui/`, and `own-firefox/tests/base/` |
| Must not touch | The list of permissions in the specification. One more permission needs a change of the specification first. |
| Must stay true | After installation the add-on is off. Damaged or newer saved state means: off, every site closed, and the panel says so. |
| Take care | Firefox stops the background script when it is idle, at any time. Nothing may exist only in its variables. The text of our pages is plain English and is kept in one place, so that it can be translated later. |
| Tests | **New:** on and off across a restart of Firefox; a stopped and restarted background script; every saved version; each needed function hidden once in the test build. **Hostile and failing:** saved state cut off, of a newer version, or with wrong values; a page of the add-on that tries to load a script, open a connection or be embedded. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. **Settings:** On or off. **Saved data:** Version 1 of the saved format, with a recorded example for later conversions. **User guide:** None. |
| Good to know | Rests on later packages adding their own sections to panel and settings, each in its own folder, so that no two packages change the same file. The add-on's ID is the working name from the specification until the owner has decided. |

Done when:

1. The add-on loads in Firefox 153, the current release and the beta version, and is off. *Evidence:* three test results.
2. On and off survive a restart of Firefox and a stop of the background script. *Evidence:* the test result.
3. Each damaged or newer saved state leads to "off" with a message in the panel. So does a Firefox without a function that nothing works without. *Evidence:* one test for each kind.
4. The manifest holds exactly the permissions of the specification, and is not allowed in private windows. *Evidence:* a test that compares the two lists.
5. The built package holds no outside code and no function that turns text into code. *Evidence:* the check of the built files.
6. A saved state whose mark is older than the version starts with the stricter behaviour until the message that the user agrees arrives from a page of ours. *Evidence:* the test result.

#### PKG-14 The connection from client to add-on

| | |
| - | - |
| Goal | The first moment the whole chain works: a call goes from a client through server and helper to the add-on and back. Afterwards every later part can be tested through the real chain. |
| Requirements | R-CON-01, R-CON-07, R-CON-08, R-CON-09, R-CON-11, R-MSG-01, R-MSG-02, R-MSG-04, R-MSG-05 |
| Prepares | R-MSG-08, R-MSG-13, R-SET-04 (the state of the connection) |
| To build | The core's side of the connection: starting the helper, the five states with their waiting times, the timer that wakes the add-on, greeting and versions, refusing wrong messages, showing the state in the panel, and telling it to the toolbar button of PKG-13. In the test build, a call that only returns what it was given. |
| Not here | Sessions and the user's yes (PKG-16). Until then no call but the test one is answered. Registration for users (PKG-30); the tests register the helper themselves. |
| Needs first | PKG-11, PKG-12, PKG-13 |
| Starts from | A helper, a server and an add-on, each tested alone. |
| Owns | `own-firefox/addon/core/connection/`, `own-firefox/addon/ui/panel/connection/`, `own-firefox/tests/connection/` |
| Must not touch | The table of states in the specification. |
| Must stay true | While the add-on is off, no helper runs. No part sends a call a second time. |
| Take care | Wrong messages can come from any program of the same user. A helper that dies at once must not lead to an endless series of starts. Firefox may stop the background script during a wait. |
| Tests | **New:** each change of state; all combinations of versions; the limits of message size. **Hostile and failing:** ten of the broken messages of PKG-10 sent by a false server; each part killed in each state; a second link that must go on working; 50 restarts of the add-on, whose old helper is still ending. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-11 to PKG-13 show whether something broke. |
| Also changes | **Documents:** `own-firefox/README.md`: how to run the chain from source. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-16 replacing "no session yet" by real sessions. Large results are produced by the test call, because no tool exists yet. |

Done when:

1. A call from the reference client reaches the add-on and comes back, on all three Firefox versions. *Evidence:* the test result.
2. While off, no helper process exists. *Evidence:* the list of processes read by the test.
3. After a stop of the background script in each state except "off", the connection is there again within 2 minutes without the user. *Evidence:* measured in the test.
4. A helper that dies at once is started at the times in the table and not more often, and no restart of the add-on takes its own old helper for another Firefox. *Evidence:* the recorded times, and the count of 50 restarts.
5. An older and a newer server get `version_mismatch` with the part that must be updated. *Evidence:* the test result.
6. Each of ten broken messages is refused as the specification says: with a usable call number the call gets `bad_request`, without one the link is closed. *Evidence:* one test for each message.
7. One byte above each size limit the link is closed, at the limit it is not, and a second link goes on working. *Evidence:* the test result for both directions.

### Permission and stop

#### PKG-15 The question window

| | |
| - | - |
| Goal | The only place where the user says yes or no. Afterwards sessions, sites and steps can ask through one tested way that no page and no program can answer. |
| Requirements | R-ASK-01, R-ASK-02, R-ASK-03, R-ASK-06, R-ASK-09, R-ASK-10, R-MOD-04 |
| Prepares | R-ASK-04, R-ASK-05, R-ASK-08, R-ASK-12, R-SITE-11 |
| To build | The line of waiting questions with its states, the window for the six kinds of question, the delay before the buttons of each question work, text shown safely, what comes from a page cleaned by the rules of PKG-08, what the client wants to enter or open shown in full, long texts and the values of a form in a box that scrolls, the notification, the end of a question when its reason is gone, and the check of who sent a message to the core. |
| Not here | When a question is asked (PKG-16 to PKG-19, PKG-22 to PKG-25). The comparison before the step (PKG-25). Firefox's own question and the state `firefox` (PKG-17). |
| Needs first | PKG-02, PKG-08, PKG-13 |
| Starts from | The add-on's base, the rules for private data, and the results of the first trial on windows. |
| Owns | `own-firefox/addon/core/questions/`, `own-firefox/addon/ui/question/`, `own-firefox/tests/questions/` |
| Must not touch | The six kinds of question and their answers in the specification. |
| Must stay true | Closing the window, a time-out and a fault all mean "no". A yes is used up by one step. |
| Take care | This is the most attacked part. Everything from a page or a client is shown as plain text with its origin. A person clicks quickly and out of habit, so the window must say in the first line what will happen. |
| Tests | **New:** each kind of question with each answer, pressed through WebDriver BiDi; the order of several questions; time-out. **Hostile and failing:** artificial clicks and keys; a double click on the first of two questions; a click at the moment when the first one goes away and the second takes its place; opening, embedding and scripting the window; messages to the core from a page, a page script and a second add-on; text with direction marks, invisible characters and 100,000 letters. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on later packages giving honest descriptions. The test build gives the window its descriptions, so that all six kinds can be tested before their packages exist. If PKG-02 found that the window stays behind others, the panel shows the question instead. PKG-25 compares the window with real calls. |

Done when:

1. No attempt from outside leads to a yes. *Evidence:* a list of all attempts with their results.
2. A click or Enter during the first 0.7 seconds of each question does nothing, also when it has just taken the place of another one. *Evidence:* the test result.
3. Each of the six kinds shows every part that R-ASK-05 names for it, with descriptions made up by the test. *Evidence:* the test result.
4. Each hostile text is shown as text, with its hidden characters visible. A marked secret from a page is taken out, and a card number that the client wants to enter stands there in full. *Evidence:* the list of texts and what the window contains.
5. A person who has never seen the window can say what a yes would do, for each of the six kinds. *Evidence:* a note on one short test with one person.

#### PKG-16 Sessions and stop

| | |
| - | - |
| Goal | An AI client can work only after the user has accepted it, and the user can end everything with one press. Afterwards each later part belongs to a session and can be stopped. |
| Requirements | R-ASK-04, R-MSG-08, R-SES-01, R-SES-03, R-SES-04, R-SES-06, R-SES-12, R-SET-09 |
| Prepares | R-MSG-12, R-SES-05, R-SES-08, R-SES-09, R-SES-10, R-SES-13, R-SES-14 |
| To build | The four states of a session, the question for a new one, the secret mark and coming back after a break, the pause after a refusal, the limit of sessions, their end, also by age, call numbers that only grow, waiting with an update of the add-on until no session is active or away, and stop in the panel, in each question window and as a shortcut. The part of the panel that lists sessions, ends one and lifts the pause. |
| Parts | Two pull requests are possible. **(a)** The states, the question, the limit of sessions, coming back after a break, call numbers: R-ASK-04, R-MSG-08, R-SES-01, R-SES-04, R-SES-06, checks 1, 2, 6 and 8. **(b)** The pause, each end of a session, updates and stop: R-SES-03, R-SES-12, R-SET-09, checks 3, 4, 5 and 7. |
| Not here | Tabs and rules of a session (PKG-17, PKG-19). The proof that stop works in the middle of each step (PKG-32). |
| Needs first | PKG-14, PKG-15 |
| Starts from | The whole chain, and a question window. |
| Owns | `own-firefox/addon/core/sessions/`, `own-firefox/addon/ui/panel/sessions/`, `own-firefox/tests/sessions/`, the stop button in `own-firefox/addon/ui/question/`, and the shortcut in `own-firefox/addon/manifest.json` |
| Must not touch | The table of session states in the specification. |
| Must stay true | The secret mark is never written to the disk by any part. Stop is stored before the panel says "stopped", and the panel says it only when no step can begin any more. |
| Take care | The name a client gives itself proves nothing, so it is shown as "calls itself". A program that connects again and again must not wear the user down. |
| Tests | **New:** each change of state; coming back within and after two minutes; the end by age, with short times in the test build; the same call sent twice, also after a break; an update while a session runs; stop with several sessions. **Hostile and failing:** another server with no mark, a wrong or an old one during a break; a program that connects 100 times after a refusal; one that asks and cancels again and again, and one that asks and says `bye`; three that ask at once, and the user refuses the first; a server that comes back before the core has noticed the break; stop followed at once by the end of Firefox. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-14 show whether the chain still works. |
| Also changes | **Documents:** None. **Settings:** The shortcut for stop, in Firefox's own list of shortcuts. **Saved data:** Sessions, in Firefox's storage in memory only. **User guide:** None. |
| Good to know | The test of an update needs a Firefox that accepts unsigned versions, for example the Developer Edition. Rests on PKG-17 and PKG-19 cleaning up rules and tabs when a session ends: this package tells them, and they act. |

Done when:

1. No way into an active session exists except the user's yes. *Evidence:* a list of all attempts with their results.
2. A server that comes back with the right mark within 2 minutes goes on without a question; every other one does not. *Evidence:* one test for each case.
3. After a refusal, and after three questions in a row that ended without a yes, 100 new connections lead to no question for 5 minutes. *Evidence:* the count printed by the test.
4. After stop, no session exists and the add-on is off, also after a restart of Firefox. *Evidence:* the test result.
5. After each kind of end, the client hears `session_ended` once and not twice. *Evidence:* one test for each reason.
6. A call number that is not higher than the last one gets `bad_request` and does not run, also after a break. *Evidence:* the count on the side of the add-on.
7. A session ends after its two time limits, a running call is not cut short, and an update waits for the end. *Evidence:* three test results.
8. When four programs ask for a session at once, the fourth gets `busy`, and a question of an active session, made by the test, still finds a place in the line. *Evidence:* the test result.

#### PKG-17 Rules per site and Firefox's permission

| | |
| - | - |
| Goal | A site is closed until the user opens it, and both locks must be open. Afterwards each later part asks one place whether it may enter. |
| Requirements | R-SITE-02, R-SITE-03, R-SITE-04, R-SITE-05, R-SITE-06, R-SITE-07, R-ASK-14 |
| Prepares | R-SES-08, R-SITE-01, R-SITE-09, R-SITE-10, R-SITE-11, R-SITE-12 |
| To build | Which site an address or document belongs to, comparing sites exactly, with the container of the tab, the four rules and their end, the question for a site, asking for and giving back Firefox's permission, the state `firefox` of a question, and the reaction when the user takes it away in Firefox. The messages with which the settings page changes a rule or marks a site "ask before every change here". The list of "always" sites in the question for a session. The note which sites a session has read, which it may hand something to, and which sites each such yes has named. The count of refused questions of the four kinds that R-SITE-09 names, and the place in the panel where the user lifts a limit. |
| Not here | Checking real documents and frames (PKG-18, PKG-21). The list of rules in the settings (PKG-29). The permission for all sites (PKG-28). |
| Needs first | PKG-15, PKG-16 |
| Starts from | Sessions and questions. No page is entered yet. |
| Owns | `own-firefox/addon/core/sites/`, `own-firefox/addon/ui/panel/refused/`, `own-firefox/tests/sites/`, and the state `firefox` in `own-firefox/addon/core/questions/` |
| Must not touch | The table of sites and the table of rules in the specification. |
| Must stay true | An unclear case is closed. "Never" wins over everything. |
| Take care | Firefox's permission is given for a host without regard to the port, ours for the exact site. Two sessions and two ports can need the same permission, so it is given back only when nobody needs it. |
| Tests | **New:** at least 60 pairs of addresses; each rule from its beginning to its end; Firefox's question answered with yes and no, or by hand if PKG-02 found that a test cannot press "no". **Hostile and failing:** look-alike hosts, the same site in two containers, trailing dots, addresses with a user name; the permission taken away during a question; Firefox's question left open, and answered too late; the background script stopped before the permission was given back. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-15 and PKG-16 show whether questions still end correctly. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** "Always" and "never" rules with their container and the mark "ask before every change here", in the saved format of PKG-13. **User guide:** None. |
| Good to know | Rests on PKG-18 asking this part before each step. Until then a test call asks "may this session enter this site?" and nothing else. |

Done when:

1. Each of the 60 or more pairs gives the expected answer. *Evidence:* the number of cases printed by the test.
2. With only one of the two locks open, the site is closed. *Evidence:* two test results.
3. After each kind of rule has ended, Firefox's own list no longer holds the host, unless another rule needs it. *Evidence:* the list read by the test.
4. An answer in Firefox after our own time is over opens nothing, and the permission is given back. *Evidence:* the test result, and Firefox's own list.
5. After two refusals in a row for a site the third call is refused without a question, and after five refusals in a row none is asked until the user lifts it in the panel. *Evidence:* the test result.

#### PKG-18 The gate

| | |
| - | - |
| Goal | The one place through which every step must pass, with its checks in a fixed order. Afterwards new tools can be added without repeating or forgetting a check. This is the centre of the design. |
| Requirements | R-MOD-01, R-MOD-05, R-MOD-07, R-SES-14, R-STEP-02, R-STEP-03 |
| Prepares | R-ERR-02, R-MSG-07, R-MSG-12, R-SES-11, R-SES-13, R-SITE-01, R-SITE-12, R-STEP-01, R-TOOL-06 |
| To build | The 16 rows of [section 11](SPEC.md#11-how-a-step-runs) as one fixed order, with the calls that each of them holds for, one step at a time for each tab, a step that needs a question alone, the line of waiting calls, script calls that name exactly one document, a plain register of which tab belongs to which session, cleaning and checking each result, noting from the form of each result which site the client has now read, whatever the tool, the decision of R-SITE-12 whether a call needs a `carry` question, the question for a big step with the answer "ask" for a tool that describes nothing, and the check of the source that no other part calls Firefox's page and tab functions. |
| Not here | The tools themselves (PKG-19 to PKG-28). The parts of checks 3 and 7 to 12 that only a tool can fill: [section 3](#3-order) says which package does it for which call. A check that has no content yet for a call answers "no". |
| Needs first | PKG-08, PKG-09, PKG-16, PKG-17 |
| Starts from | Sessions, site rules, questions, and the two sets of rules. |
| Owns | `own-firefox/addon/core/gate/order`, `own-firefox/addon/core/gate/queue`, `own-firefox/addon/core/tabs/register`, `own-firefox/tests/gate/` |
| Must not touch | The order of the checks in the specification. |
| Must stay true | If a check fails, is missing or ends with an error, the step does not run. |
| Take care | Between the last check and the step nothing may wait. A tool that leaves out its description of the step gets a question, not a free pass. Until PKG-25 there is no `carry` question. A call that needs one is refused until then; it is never let through because the question is missing. |
| Tests | **New:** the order of the checks for a test step of each of the three groups of calls; each check made to fail once; two sessions at once; a tab of the user on an "always" site, searched for our script. **Hostile and failing:** each check made to break with an error; a page that moves on between check and step; 21 calls at once. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** `own-firefox/README.md`: how a new tool is added through the gate. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on every later package going through the gate. The check of the source makes sure of it, and it fails the automatic run. |

Done when:

1. Each check, made to fail, ends the call with the code that the specification names for it. For checks 1 to 13 the step does not happen, and for checks 1 to 10 the test page notices nothing at all, except that its window loses the focus while a question is open. *Evidence:* one test result for each check.
2. Each check, made to break with an error, gives `internal_error`, and the same holds for what the test page notices. *Evidence:* one test result for each check.
3. A call to one of Firefox's page functions from another part makes the automatic run fail. *Evidence:* a test with such a call added on purpose.
4. A step meant for one document never runs in the next one. *Evidence:* 100 rounds with a page change at the moment of the step.
5. A call for which a check has no content yet is refused. So is the first step on a site with an "always" rule, which would need a `carry` question. *Evidence:* one test for each of the checks 3 and 7 to 12.
6. A tab of the user on a site with an "always" rule holds no script of ours. *Evidence:* a search in that tab.
7. Each way of reading that R-SITE-12 names is noted: a part of a page, one of a frame, a picture, a title, and an answer without any text. *Evidence:* one test call for each way.
8. A session whose time is over starts no further step. It ends after the last step that is in a page, and each call that waited, in the line or for a question before its step, gets `session_ended`. A call whose step is done is never refused. *Evidence:* one test for each of the moments that R-SES-14 names.
9. While a `step` question is open, a step in another tab, on another site or in another session waits, and reading does not. Of two steps that both need a question, the second question comes after the first step has ended. *Evidence:* five test results.

#### PKG-19 Tabs of a session

| | |
| - | - |
| Goal | A client works only in its own tabs, and the user sees which ones these are. Afterwards the first real tools exist: status, and listing, opening, showing and closing tabs. |
| Requirements | R-SES-02, R-SES-07, R-TAB-02, R-TAB-03, R-TAB-04, R-TAB-05, R-TAB-06, R-TAB-07, R-TAB-08, R-TAB-09, R-TAB-10, R-TOOL-10, R-TOOL-11, R-TOOL-21 |
| Prepares | R-SES-05, R-SES-08, R-TAB-01 |
| To build | Which tab belongs to which session, on top of the register of PKG-18, the tab group with its name, tabs opened by tabs, the question for a tab moved into the group and its limits, sharing and taking back a tab in the panel, the limit, cleaning up at the end of a session, the content of checks 3, 8 and 12 for these tools and the refusal at check 9, and the tools `status`, `tabs_list`, `tab_open`, `tab_show` and `tab_close`. |
| Parts | Three pull requests are possible. **(a)** Tabs and group, end of a session, `status`, `tabs_list`: R-SES-02, R-SES-07, R-TAB-02, R-TAB-03, R-TOOL-10, R-TOOL-11, check 4. **(b)** `tab_open`, `tab_show`, `tab_close`, tabs opened by tabs, the limit: R-TAB-04, R-TAB-08, R-TAB-09, R-TOOL-21, checks 1, 3 and 6. **(c)** Handing over, dragging, taking back, crash: R-TAB-05, R-TAB-06, R-TAB-07, R-TAB-10, checks 2 and 5. |
| Not here | Going to another address in a tab, redirects and slow pages (PKG-22). The question about entered text when a page is left (PKG-24). |
| Needs first | PKG-18 |
| Starts from | The gate with a test step, and site rules. |
| Owns | `own-firefox/addon/core/tabs/`, `own-firefox/addon/ui/panel/tabs/`, `own-firefox/tests/tabs/` |
| Must not touch | The gate's order of checks. |
| Must stay true | A tab outside the session is invisible to it, also as a number. A session's end closes no tab. |
| Take care | The user moves, groups and closes tabs at any moment, and other add-ons can too. A tab that comes into the group by any way but the user's yes must not become usable. |
| Tests | **New:** each way into and out of the group; all tools with two sessions. **Hostile and failing:** a second add-on that pushes a tab into the group, also while the line of questions is full and while the background script is stopped, the same tab again and again, and always new ones; an artificial click on "Share this tab"; a page that opens 30 tabs; short addresses with a key or another host in the path; the group dissolved in the middle of a step; Firefox killed and restored. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-16 to PKG-18 show whether rules and stop still hold. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** The tabs of each session, in Firefox's storage in memory only. **User guide:** None. |
| Good to know | Rests on PKG-22 for everything that can happen while a page loads. Here `tab_open` handles a plain page and a site that is closed, and refuses every address that has a query, a fragment, more than 200 characters, a part that looks like a key, or one of the signs `@`, `=`, `%` and `//` in its path, because the question for these comes with PKG-22. PKG-31 repeats the test of foreign tabs with every tool. |

Done when:

1. With 10 foreign tabs and a second session, no answer of these five tools hints at them. *Evidence:* the test result with marked titles.
2. Each way out of the group ends the access at once, also during a step. *Evidence:* one test for each way.
3. A handed-over tab is closed only after a yes, an own tab at once. *Evidence:* the test result.
4. After the end of a session, its group and rules are gone and its tabs are still open. *Evidence:* one test for each way a session can end.
5. A tab that another add-on or the user moves into the group cannot be used or seen by the client before the user's yes, and without it the tab is taken out again. *Evidence:* the test result for both.
6. Tabs opened by tabs join with a closed site, up to the limit of 20 and no further. *Evidence:* the test result with 30 tabs.

### Reading and acting

#### PKG-20 Names, roles and states of page elements

| | |
| - | - |
| Goal | A page is described the way a screen reader would: what each element is, what it is called and what state it is in. Afterwards reading, finding and the big-step rules use the same words for the same control. |
| Requirements | R-TOOL-13 |
| Prepares | R-ASK-05, R-PRIV-03 |
| To build | For one element: its role, its name in the fixed order of sources, its states, whether it can be used, and whether a person can see it. The description of a step in the form that [section 9](SPEC.md#9-big-steps) gives, as far as the page can know it, with the control that an element belongs to, the form or group around it, the kind of dialog it stands in, and the text around it that a question shows. |
| Not here | Going through a whole page and giving out references (PKG-21). Deciding about the step (PKG-09). |
| Needs first | PKG-08, PKG-09, PKG-10 |
| Starts from | The two sets of rules, the list of kinds in `protocol/`, and the tiny add-on of PKG-01, which is enough for tests in a real Firefox. |
| Owns | `own-firefox/addon/page/describe/` and `own-firefox/tests/describe/` |
| Must not touch | The order of names and the list of states in the specification. |
| Must stay true | A private field gives its name and "filled" or "empty", never its value or length. |
| Take care | Pages can change the built-in functions of their own world. The page script runs apart from it and must use only Firefox's own versions. Names can be very long or built in a circle. |
| Tests | **New:** at least 60 cases in a real Firefox: native controls, ARIA roles, links that work as buttons, elements inside a button and inside a link, a button inside a link, labels in every order, shadow roots. **Hostile and failing:** labels that point at each other; a name of a million letters; a page that changes built-in functions. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-21 calling it for each element and PKG-23 for each step. It can be built at the same time as the packages from PKG-11 on, because it needs neither helper nor server. Knowledge of ARIA helps. |

Done when:

1. Each of the 60 or more cases gives the expected role, name and states. *Evidence:* the number of cases printed by the test.
2. For at least 20 of them, the name agrees with what Firefox itself reports to screen readers, or the difference is explained. *Evidence:* a table in the test folder.
3. Labels in a circle and very long names end within 100 ms. *Evidence:* measured in the test.
4. The step description of each control on the pages of PKG-20's own tests has all parts that a page can know. *Evidence:* a test that fills in the core's parts with fixed values and calls the rule function with each.

#### PKG-21 Reading a page

| | |
| - | - |
| Goal | The client can read pages on open sites, without private data and without anything from closed sites. Afterwards the add-on is useful for the first time: questions about a page can be answered. |
| Requirements | R-NAV-09, R-PRIV-02, R-PRIV-04, R-PRIV-11, R-SITE-08, R-TOOL-03, R-TOOL-05, R-TOOL-07, R-TOOL-12, R-TOOL-14, R-TOOL-15, R-TOOL-16 |
| Prepares | R-MSG-09, R-NAV-08, R-PRIV-01, R-PRIV-03, R-STEP-07, R-STEP-08 |
| To build | The tools `read_page`, `read_text` and `find`; references that belong to one document; frames, each checked by itself; going on after a cut; leaving out what a person cannot see; cleaning in the page script and again in the core, and treating a doubtful field as private; the way a page is written down, line by line; noting which links a page offered, with their names and download marks; finding out the language of a page; the content of check 7 for the references `inside` and `from`. |
| Parts | Three pull requests are possible. **(a)** References and `read_page` with frames: R-NAV-09, R-SITE-08, R-TOOL-05, R-TOOL-07, R-TOOL-12, checks 1, 3 and 4. **(b)** Cleaning in both places and doubtful fields: R-PRIV-02, R-PRIV-04, R-PRIV-11, checks 2 and 7. **(c)** `read_text`, `find`, cutting, declared size: R-TOOL-03, R-TOOL-14, R-TOOL-15, R-TOOL-16, checks 5, 6 and 8. |
| Not here | Waiting for something (PKG-23). Pictures (PKG-28). Going to an address (PKG-22). |
| Needs first | PKG-03, PKG-19, PKG-20 |
| Starts from | Tabs with a page in them, the gate, and descriptions of single elements. |
| Owns | `own-firefox/addon/page/read/`, `own-firefox/addon/page/refs/`, `own-firefox/addon/page/clean/`, `own-firefox/addon/core/gate/read`, `own-firefox/addon/core/tabs/refs`, `own-firefox/tests/read/` |
| Must not touch | The rules for private data. A miss is reported to and corrected in `addon/core/private/`, with a new case. |
| Must stay true | Values of private fields never leave the page script. A reference is never given to a second element. |
| Take care | A page can hold instructions for the AI model, hidden or open. We cannot make them harmless; we mark page text as page text and leave out what is hidden. Pages with very many elements must not block Firefox. |
| Tests | **New:** a page with each kind of element, compared line by line; frames of open and closed sites in both orders; pages of 1, 2.5 and 50 times the size limit. **Hostile and failing:** a page marked with a wrong language; a page whose language cannot be found out, with and without a mark; a page half in one language and half in another; 500 frames of different closed sites; at least 40 names that try to begin a new line or to look like a reference; a field whose marks cannot be read; marked secrets in fields, text, titles, addresses and frames; each way of hiding text; a page that changes while it is read; references used after 1,000 changes. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-19 show whether tabs still behave. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-31 to repeat the search for secrets with every tool. The pages of PKG-03 are good first examples. |

Done when:

1. The page with each kind of element gives exactly the expected lines. *Evidence:* the comparison printed by the test.
2. No marked secret of a supported case is in any message, not even between the page script and the core. *Evidence:* a search in the recorded messages of a test build.
3. Frames of closed sites appear only as a site with a count. *Evidence:* the test result.
4. No hostile name begins a line, ends its quotation marks or looks like a reference. *Evidence:* the number of names printed by the test.
5. Reading on after a cut gives the whole page without a gap or a repeat. *Evidence:* the comparison for three sizes.
6. A person can answer the questions of T-01 and T-14's text part from the results alone, and T-14's chart is honestly missing. *Evidence:* the results in the pull request.
7. A field whose marks cannot be read, whose check fails, or that has no name in a form with a private field is treated as private. *Evidence:* one test for each reason.
8. A page of 40,000 Japanese characters read with Claude Code stays in the conversation. *Evidence:* a note with versions.

#### PKG-22 Going to addresses

| | |
| - | - |
| Goal | The client can open and leave pages, and no turn on the way leads into a closed site. Afterwards all ways in which a page can arrive are handled in one place. |
| Requirements | R-NAV-01, R-NAV-03, R-NAV-04, R-NAV-05, R-NAV-06, R-NAV-08, R-TOOL-20 |
| Prepares | R-BIG-06, R-NAV-02, R-STEP-09 |
| To build | The tool `navigate` with address, back, forward and reload; which addresses are allowed; asking before a known target is loaded; checking the site that was really reached; slow, endless and failing pages; the question for addresses that are long or could carry something (R-NAV-08); the parts of an address, also when it is loaded again, and the names of the links that offered it, in the description for the big-step rules; the content of checks 8, 9 and 12 for `navigate`, and of check 9 for `tab_open`; leaving, closing and showing a tab whose page we may not enter; and the same care for `tab_open`. |
| Not here | What a click or a form sets off (PKG-23). The question about entered text (PKG-24). The question before something is handed to a site (PKG-25). |
| Needs first | PKG-21 |
| Starts from | Tabs and reading. |
| Owns | `own-firefox/addon/core/gate/load`, `own-firefox/tests/addresses/` |
| Must not touch | The comparison of sites in `addon/core/sites/`. |
| Must stay true | A closed site reached by a turn tells the client its site name and nothing else. Form data is never sent a second time. |
| Take care | A redirect has already happened when we see it. We say so and do not claim to have prevented the visit. Addresses can carry data out, which is why long ones ask. |
| Tests | **New:** at least 40 addresses; fast, slow and endless pages; back, forward and reload after a sent form; a closed site, a PDF and Firefox's error page left, closed and shown. **Hostile and failing:** redirects by server, script and `meta`, several in a row; wrong certificate; no answer; a download; Firefox's own sign-in window; an address one character below and above the limit; one that holds another address, plain, encoded twice and in Base64; one that holds a key; an address that deletes something. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-19 show whether `tab_open` still behaves. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-23 for links and new tabs. The web server of PKG-01 already offers slow answers, redirects and broken connections. |

Done when:

1. Before the yes for an address on a site without a rule, the test site has recorded no request. *Evidence:* the list of requests.
2. After each kind of redirect to a closed site, no marked path, title or text is in any message. *Evidence:* one test for each kind.
3. Each failing load gives `load_failed` with a fitting hint. *Evidence:* one test for each kind.
4. A tab of the client's own on a closed site can be left, closed and shown, and the result says nothing about its page. The question in a handed-over tab follows in PKG-24. *Evidence:* one test for each of the three.
5. A reload after a sent form does not send it again. *Evidence:* the count on the test site.
6. Each reason for an `address` question leads to one, and the same address offered by a page does not, except when it is too long. *Evidence:* one test for each reason.
7. `navigate` and `tab_open` with an address that deletes, that a link called "Delete" offered, or that a page offered as a download, ask before anything is loaded. So does loading such an address again, and an address whose links the background script has forgotten. *Evidence:* the list of requests.

#### PKG-23 Clicking, pointing, scrolling and waiting

| | |
| - | - |
| Goal | The client can use a page, and each result says honestly what was seen to happen. Afterwards the way a step runs is complete, and typing can build on it. |
| Requirements | R-NAV-02, R-NAV-07, R-PRIV-09, R-STEP-04, R-STEP-06, R-STEP-10, R-TOOL-17, R-TOOL-22, R-TOOL-23, R-TOOL-24, R-TOOL-28 |
| Prepares | R-ASK-05, R-ASK-08, R-ERR-02, R-SES-11, R-STEP-01, R-STEP-05, R-STEP-07, R-STEP-08, R-STEP-11, R-TOOL-08 |
| To build | The tools `click`, `hover`, `scroll` and `wait_for`; bringing an element into view and checking that nothing covers it; the events of a pointer; the last comparison and the first event in one go; a time by which each step must have begun, and one at which it ends; watching for changes afterwards; the three outcomes; open dialogs; watching the page for a moment before a step; the target of a link and of a form; links that open a new tab, also in another container; the description of the step for the big-step rules, with the parts that only the core knows, such as `closed_frame`, and the question that may follow; the content of checks 7, 8, 11 and 12 for these four tools. |
| Parts | Three pull requests are possible. **(a)** How a step runs, with `click`: R-STEP-04, R-STEP-06, R-STEP-10, R-TOOL-22, checks 1, 3, 4, 6 and 8, and of R-STEP-01 all but the comparison of the form and the text around the element. **(b)** `hover`, `scroll`, `wait_for`, double and right click: R-PRIV-09, R-TOOL-17, R-TOOL-23, R-TOOL-24, R-TOOL-28, checks 5 and 9. **(c)** Links, forms, new tabs and the table of section 12: R-NAV-02, R-NAV-07, checks 2, 7 and 10. |
| Not here | Keys and text (PKG-24), other fields (PKG-25). Clicks that look real to a page: Firefox does not offer them to add-ons. |
| Needs first | PKG-05, PKG-22 |
| Starts from | Reading, addresses and the gate with places for checks 7, 8 and 11 to 13. |
| Owns | `own-firefox/addon/page/act/`, `own-firefox/addon/page/watch/`, `own-firefox/addon/core/gate/click`, `own-firefox/tests/click/` |
| Must not touch | The rules for big steps. A miss is reported to and corrected in `addon/core/bigsteps/`, with a new case. |
| Must stay true | A step runs at most once. "Done" is said only if something changed. |
| Take care | A click can delete, buy or send. A control's name can lie. Background tabs run slowly, so waiting must not rely on short timers. |
| Tests | **New:** covered, moving, tiny and wrapped elements; double and right click; scrolling inside a page part; each condition of `wait_for` in front and in the background; each row of the table in [section 12](SPEC.md#12-addresses-frames-new-tabs-and-other-turns). **Hostile and failing:** a page that changes the target between check and click, or when it is brought into view; an element inside a link to a closed site; "Continue" beside a frame of a closed site with fields for a card, and beside one of an open site; a link that changes its address during the click; a button that has another name after the first of two clicks; stop while a page still works on the first of two clicks; a page that is busy when the step arrives; a page that records every event, scrolling and change of focus, while the gate refuses at check 10; a page that is blocked for longer than the time of a step; `find` and `wait_for` asked for the beginning of a marked secret; a page with a running clock that ignores our click; dialogs and an endless loop; a control that ignores us; one that sends without a visible change. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-21 and PKG-22 show whether reading and loading still behave. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-32 for stop in the middle of a click. What we send is not a real user input, and pages can tell. Experiments P-02 and P-24 show what that means. |

Done when:

1. A page that records events sees the expected order, once for each click. *Evidence:* the recorded list.
2. Each row of the table in section 12 has a test that passes. *Evidence:* the list of rows and results.
3. A control that ignores us gives `no_visible_change` with the outcome "unknown". *Evidence:* the test result.
4. A step that was given up, or that came too late to begin, never reaches the page. *Evidence:* a page that is blocked and then goes on, with its list of events.
5. `find` and `wait_for` answer the same to a right and a wrong beginning of a secret. *Evidence:* the test result for each kind of secret.
6. With an open dialog, the client gets an answer within 11 seconds and can still read other tabs. *Evidence:* measured in the test.
7. Tasks T-09, T-11 and T-13 can be done with the reference client by a fixed list of calls. *Evidence:* the end-state checks of the test pages.
8. If the page changes the element at any point between check and first event, the page sees no event of the step. *Evidence:* one test for each point, among them the last one before the click.
9. `scroll`, `wait_for`, `hover`, double and right click do what the specification says, in front and in the background. *Evidence:* the test result for each.
10. A form or link whose known target is a closed site leads to a question before any request, also when a button names its own target, or when the click goes to an element inside the link. *Evidence:* the list of requests on the closed test site.

#### PKG-24 Typing and keys

| | |
| - | - |
| Goal | The client can write into fields and editors, and the result says whether the text really stands there. Afterwards forms can be filled in and sent. |
| Requirements | R-NAV-10, R-NAV-11, R-PRIV-03, R-PRIV-10, R-STEP-05, R-STEP-09, R-STEP-11, R-TOOL-25, R-TOOL-26 |
| Prepares | R-ERR-02, R-PRIV-06, R-PRIV-07, R-SES-11, R-TOOL-08 |
| To build | The tools `type_text` and `press_key`; line by line insertion with a comparison at the end; the usual effect of Tab, Enter, Space, Backspace and Delete; the check before each part that the cursor is still in the field and that nobody has stopped the step; the question for a card number or a key in the text; leaving text that the client itself has entered as it is when it is read back; keeping a private value out of all results after its form was sent by address; and noticing entered text before a page is left; the content of checks 7, 8, 11 and 12 for both tools. |
| Parts | Three pull requests are possible. **(a)** `type_text`: R-PRIV-03, R-TOOL-25, checks 1, 7 and 8. **(b)** `press_key`, and what is done when a form is sent: R-PRIV-10, R-STEP-05, R-STEP-11, R-TOOL-26, checks 2, 3, 6 and 9. **(c)** Text that would be lost: R-NAV-10, R-NAV-11, R-STEP-09, checks 4 and 5. |
| Not here | Lists, dates, check boxes and refusing private fields in all tools (PKG-25). Copy and paste through the clipboard, which version 1 does not have. |
| Needs first | PKG-04, PKG-23 |
| Starts from | Clicking with its outcomes, and test pages with forms. |
| Owns | `own-firefox/addon/page/type/`, `own-firefox/addon/core/gate/type`, `own-firefox/tests/type/` |
| Must not touch | The way outcomes are decided in `addon/page/watch/`. |
| Must stay true | Text is never typed a second time, and never followed by Enter unless the client asks for that key. |
| Take care | Rich text editors keep their own copy of the text and may drop or double it. Pressing Enter in a chat sends a message. The user may be writing in the same field. |
| Tests | **New:** text field, text area, editable element, React field, Quill, Lexical and ProseMirror with 1, 3 and 40 lines; each key with and without scripts of the page; a field and a control below the visible part of the page; leaving a page with entered text. **Hostile and failing:** a field that changes the text; a field that disappears after half of it; an editor that refuses a line; Enter on a link to a closed site; Delete while nothing has the focus; a card number entered in two parts; a draft of the user that would be replaced; a page that moves the cursor into a password field in the middle of a text; stop in the middle of a text; all 10,000 four-digit numbers entered and read back beside a filled PIN field; a sign-in form that puts the password into the address, with a redirect and with links that repeat it. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-22 and PKG-23 show whether leaving a page and clicking still behave. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. The two editors that PKG-04 has not brought are added as fixed test dependencies. |
| Good to know | Rests on PKG-25 for the refusal of private fields; until then this package refuses fields of type `password` itself. Experiments P-22 and P-23 show which way of typing works in which editor. |

Done when:

1. In the text field, the text area and the React field, the stored text equals the sent text at all three lengths. For each editor and length the table says whether it does, and wherever it does not, the result says `text_matches: false`. *Evidence:* a table printed by the test.
2. Enter in a chat-like field, in a one-line field outside every form, in a search field and in a form leads to the answer that the rules demand. Without an HTML form, Enter presses no button. *Evidence:* the test result.
3. After a form with a private field was sent by address, the value is in no message, whatever the field is called. *Evidence:* a search in the recorded messages.
4. Leaving a handed-over tab with entered text asks first, also if its page is closed to the client. So does replacing text there that the client has not entered. An own tab reports it. *Evidence:* one test for each.
5. Tasks T-03, T-05, T-07 and T-10 can be done with the reference client by a fixed list of calls. *Evidence:* the end-state checks of the test pages.
6. A text with a card number or a key asks, wherever it is entered. *Evidence:* the test result for both tools.
7. When the cursor leaves the field, or the user presses stop, nothing more is entered. *Evidence:* the content of both fields.
8. Reading back what the client has entered never shows by a gap what a private field holds. *Evidence:* the count of 10,000 numbers.
9. `click`, `hover` and `press_key` say `done` only if something changed, and say when the page was already changing. *Evidence:* the test result for each tool.

#### PKG-25 Other fields, and what a yes covers

| | |
| - | - |
| Goal | All kinds of fields can be set, private ones are refused everywhere, a yes holds for exactly what was shown, and nothing is handed to a site for the first time without the user knowing. Afterwards everything version 1 can do in a page exists. |
| Requirements | R-ASK-05, R-ASK-07, R-ASK-08, R-ASK-13, R-BIG-06, R-PRIV-06, R-PRIV-07, R-SITE-09, R-SITE-12, R-STEP-01, R-TOOL-27 |
| Prepares | R-ERR-02, R-SET-03, R-SITE-10, R-TOOL-08 |
| To build | The tool `set_field` for text, numbers, dates, colours, ranges, lists, check boxes and radio buttons; the refusal of private fields in all three writing tools; the level at which each of the six changing tools asks, also for a single site; the `carry` question of R-SITE-12, for which check 10 has said "no" until now; several questions in one call; the full comparison between question and step, with the text around the element; and the message with which the settings page changes the level. |
| Parts | Three pull requests are possible. **(a)** `set_field`, and what may not be entered: R-ASK-07, R-PRIV-06, R-PRIV-07, R-TOOL-27, checks 1, 4 and 5. **(b)** The comparison and the level: R-ASK-08, R-BIG-06, R-STEP-01, checks 2 and 7. **(c)** The `carry` question, several questions in one call, refused questions: R-ASK-05, R-ASK-13, R-SITE-09, R-SITE-12, checks 3, 6 and 8. |
| Not here | The switch for the level in the settings (PKG-29). Uploading files, which version 1 does not have. |
| Needs first | PKG-24 |
| Starts from | Clicking and typing. |
| Owns | `own-firefox/addon/page/fields/`, `own-firefox/addon/core/gate/compare`, `own-firefox/tests/fields/` |
| Must not touch | The states of a question in `addon/core/questions/`. |
| Must stay true | A value for a private field appears in no question, result or list. |
| Take care | The gap between question and step is where a page can cheat. Each part of what was shown is compared, not only the element. |
| Tests | **New:** each kind of field, plain and in React; each tool at the level "every change"; one call that needs three questions, each answered after 60 seconds. **Hostile and failing:** between question and step the page changes the name, kind, form target, document, frame, a hidden or private field of the form, a price beside the button, the address, or replaces the element by an equal-looking one; the same yes used twice; a yes that comes 6 seconds late; a page on one open site that asks the client to bring back a marked text from another, in an address, a search field, a draft and a comment, as a whole, key by key, as the value of a field and by choosing one of 1,000 links; all of this, but the links, once more after an earlier yes for the first site; a text from a file, with nothing read before; a page that records everything it can notice before the yes to a `carry` question; a card number and a key by `set_field`; a draft of the user that `set_field` would replace; the questions `site`, `address`, `carry` and `step` refused, cancelled and left without an answer again and again; a letter by `press_key` while the cursor of the user is in a password field; a form with one field and the button "Go". **Full run:** `npm test` in `own-firefox/`; the tests of PKG-15, PKG-23 and PKG-24 show whether questions and steps still behave. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** The level, in the saved format of PKG-13. **User guide:** None. |
| Good to know | Rests on PKG-29 for changing the level by hand; the tests set the saved value. A list made of page elements is used by clicking, not with `set_field`. |

Done when:

1. Each kind of field holds the wanted value afterwards, and the page has received the usual events. *Evidence:* a table printed by the test.
2. Each of the listed changes between question and step leads to `page_changed`, and the page sees no event of the step. *Evidence:* one test for each change.
3. With an "always" rule, the first step on a site in a session asks, of whatever kind it is and whatever was read before, and the question names the sites read. A second step does not ask, and neither do reading and the start page. After one more site was read, text of the client's own asks again and names that site, and a click does not. *Evidence:* the test result for each tool.
4. Each private field of the test pages is refused in all three writing tools. *Evidence:* the test result.
5. Tasks T-04, T-06 and T-12 can be done with the reference client by a fixed list of calls. *Evidence:* the end-state checks of the test pages.
6. Each of the six kinds of question, brought about by a real call, shows what R-ASK-05 names, and it is what then happens. *Evidence:* the window compared with the call and with what the page received.
7. At "every change", each of the six tools asks for each call that the table in the specification names, also when only the site is marked so. *Evidence:* the test result for each tool.
8. A `site`, `address`, `carry` or `step` question that was refused twice in a row is not asked a third time, and after five refusals in a row none is asked, until the user lifts it. *Evidence:* one test for each of the four kinds and one for the five.

#### PKG-26 First measurement of ignored input

| | |
| - | - |
| Goal | A number for the main known weakness, as early as possible: how often real sites ignore input that does not come from the user. Afterwards the owner and contributors know whether version 1 is worth finishing as planned or whether precise mode must come sooner. |
| Requirements | None |
| To build | The published list of 50 sites with its date, the written steps, the result form, the three controls on each site, chosen and written down by a second person before anyone tries a tool there, and one run of both parts with both tools. On the same sites also a count of forms, or texts around their buttons, that change by themselves within 30 seconds. |
| Not here | The second measurement on the version that is compared (PKG-38). Building precise mode, which these documents do not plan. |
| Needs first | PKG-05, PKG-25 |
| Starts from | All tools for acting, loaded as a temporary add-on. |
| Owns | `own-firefox/compare/m1/`, and the result as a new entry in `docs/own-firefox/ASSESSMENT.md` |
| Must not touch | The rule for the list of sites and the limits of 85, 90 and 95% in `DEFINITION.md`. |
| Must stay true | The list is published before the first step, and no site is exchanged afterwards because of its result. |
| Take care | Only this package, question 10 of PKG-02 and the second measurement in PKG-38 visit real sites. A person does it with a new profile, without any account, sends nothing, buys nothing, and presses nothing that could trouble a site. No page content and no picture is published, only "works" or "does not work" for each step. |
| Tests | **New:** none that run by themselves; the written steps are the test. **Hostile and failing:** a step that does not work by hand is not counted, and is listed. **Full run:** `npm test` in `own-firefox/` passes on the version that is measured. |
| Also changes | **Documents:** `ASSESSMENT.md`, one new entry with date and versions. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | It is the first run of [measurement M-1](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored). Rests on nothing that is not built. It also needs Chrome with Claude in Chrome and a plan that includes it. What the result means is in the [definition](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored). This first run decides only the order of later work: below 85%, precise mode becomes the first work after version 1. Whether claim 2 may be made is decided in PKG-38, on the version that is compared. |

Done when:

1. The list, its date, the chosen controls and the written steps were published before the first step. *Evidence:* the two commits in their order.
2. Each of the 150 steps of part B has a result by hand, through the add-on and through Claude in Chrome, and each of the 50 sites has an entry on whether a form or the text around its button changes by itself. *Evidence:* the filled-in form.
3. Each hard control of part A has a result for each tool. *Evidence:* the filled-in form.
4. A second person repeats ten sites and reports each difference. *Evidence:* their form in the pull request.
5. The result stands in `ASSESSMENT.md` with the share for each tool, whatever it is. *Evidence:* the new entry.

### What the user sees, and set-up

#### PKG-27 The list of actions

| | |
| - | - |
| Goal | The user can look up what was done, when, on which site and with whose yes. Afterwards the panel has something to show, and a surprise can be explained. |
| Requirements | R-SET-05, R-SET-06 |
| Prepares | R-SES-13 |
| To build | A short note for each call with the seven things the specification names, the last 500 of them, a page that shows them newest first, and a button that clears them. |
| Not here | Showing the running step (PKG-29). Keeping the list after Firefox closes, which version 1 does not do. |
| Needs first | PKG-19 |
| Starts from | The gate and the first tools. |
| Owns | `own-firefox/addon/core/journal/`, `own-firefox/addon/ui/journal/`, `own-firefox/tests/journal/` |
| Must not touch | The gate's order. The note is written at a place the gate already offers. |
| Must stay true | No address, title, text or typed value is ever in the list. |
| Take care | A list of actions is itself private. It stays in memory, and no button sends or exports it. |
| Tests | **New:** each outcome gives one note; 501 calls; clearing; reading after the end of a session and after stop. **Hostile and failing:** marked values in every input and page field are searched in the list; a client name full of special characters. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-18 show whether the gate still behaves. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** The list, in Firefox's storage in memory only. **User guide:** None. |
| Good to know | Rests on later tools giving nothing new to note. It can be built at the same time as PKG-20 to PKG-25. |

Done when:

1. Each call, also a refused one, gives exactly one note with the seven things. *Evidence:* the test result.
2. No marked value is found in the list or its page. *Evidence:* a search after the test.
3. The list is still there after stop, and gone after a restart of Firefox. *Evidence:* two test results.
4. The page can be used with the keyboard alone. *Evidence:* the test result.

#### PKG-28 Screenshots with covered areas

| | |
| - | - |
| Goal | The client can see pictures, charts and layout, while private fields and closed sites are covered. Afterwards the last tool of version 1 exists. |
| Requirements | R-SHOT-01, R-SHOT-02, R-SHOT-03, R-SHOT-04, R-SHOT-05, R-SHOT-06, R-SHOT-07, R-SHOT-08 |
| To build | The tool `screenshot`; measuring, taking, measuring again; covering; making the picture smaller; the switch in the settings with its explanation, Firefox's permission for all sites, the restart, and giving the permission back; the content of check 7 for a single element. |
| Parts | Two pull requests are possible. **(a)** Measuring, taking and covering, with the permission given by the test: R-SHOT-03 to R-SHOT-08, checks 1, 5 and 6. **(b)** The switch and Firefox's permission: R-SHOT-01, R-SHOT-02, checks 2, 3 and 4. |
| Not here | Recording films or many pictures, which version 1 does not have. Recognising secrets that are part of a picture, which we cannot do and say so. |
| Needs first | PKG-02, PKG-21 |
| Starts from | Reading with all rules for private data, and the results of the first trial on covering. |
| Owns | `own-firefox/addon/core/capture/`, `own-firefox/addon/core/gate/picture`, `own-firefox/addon/page/measure/`, `own-firefox/addon/ui/settings/screenshots/`, `own-firefox/tests/capture/` |
| Must not touch | The rule that only the gate may ask for a picture. |
| Must stay true | Off after installation. The uncovered picture never leaves the part that takes it. |
| Take care | With this switch on, Firefox itself no longer keeps sites closed; only our rules do. Pages move between measuring and taking. Zoom, rotated frames and dark pages shift or hide what has to be covered. |
| Tests | **New:** the colour of marked areas read from the picture at three zoom levels, light and dark; one element; a tab in the background. **Hostile and failing:** a field that moves and returns between the measurements; running animations; rotated frames; a failure in each step of covering; all sites granted in Firefox's own settings. **Full run:** `npm test` in `own-firefox/`, and the tests of PKG-17 and PKG-21 a second time with the switch on. |
| Also changes | **Documents:** One entry in `ASSESSMENT.md` with the result for moving pages. **Settings:** Screenshots on or off. **Saved data:** The wish for screenshots, in the saved format of PKG-13. **User guide:** None. |
| Good to know | Rests on PKG-36 to repeat the safety checks with the switch on. If PKG-02 found covering on moving pages unreliable, pictures of such pages are refused. |

Done when:

1. In no picture of a page on which nothing returns to its place is a marked area visible, for each such page, zoom level and colour scheme. *Evidence:* the colours read by the test.
2. While the switch is off, no picture is taken, also if Firefox allows all sites. *Evidence:* the test result.
3. Turning the switch off gives Firefox's permission back at once. *Evidence:* Firefox's own list read by the test.
4. Every site rule holds the same with the switch on. *Evidence:* the tests of PKG-17 with the switch on.
5. The result for the page with a field that moves and returns is published, good or bad. It does not block this package. *Evidence:* the entry in `ASSESSMENT.md`.
6. The uncovered picture leaves the part that takes it in no case, also when each step of covering fails once. *Evidence:* one test for each step.

#### PKG-29 Panel, settings and first page

| | |
| - | - |
| Goal | A person can see at one glance what is going on, change every rule, and understands the add-on before switching it on. Afterwards version 1 is complete on the add-on's side. |
| Requirements | R-ASK-11, R-SET-03, R-SET-04, R-SET-08, R-SITE-10 |
| Prepares | R-REL-08, R-SITE-11 |
| To build | The panel as one page made of the sections that exist (connection, sessions, refused questions, tabs) and new ones for the running step and opened sites; the look of the four states of the toolbar button; the page on which the user agrees to a new power; the settings with level, rules and versions; the page after installation; and the use of all windows with keyboard and screen reader. |
| Not here | The question window's content (PKG-15), the switch for screenshots itself (PKG-28), the written guide (PKG-35). |
| Needs first | PKG-25, PKG-27, PKG-28 |
| Starts from | All parts of the core and their small sections. |
| Owns | `own-firefox/addon/ui/panel/`, `own-firefox/addon/ui/settings/`, `own-firefox/addon/ui/first/`, except the sections owned by PKG-14, PKG-16, PKG-17, PKG-19 and PKG-28, and `own-firefox/tests/ui/` |
| Must not touch | Anything in `addon/core/`. These pages show, ask, and send the messages that PKG-13, PKG-16, PKG-17, PKG-25 and PKG-28 have built; they decide nothing. If a message is missing, it is added there, in a pull request of its own. |
| Must stay true | Stop is always visible in the panel and takes one press. |
| Take care | Too many words are not read. The first page must say that the AI client sends what it receives to its own provider. A rule for a site must be easy to take back. |
| Tests | **New:** each switch and rule changed and checked in the next step; automatic check of contrast, names and keyboard order in all our windows. **Hostile and failing:** artificial clicks and keys on a rule, the level and the screenshot switch; the settings page opened or embedded by a page, or opened with other values in its address; 200 rules, long site names, letters of other scripts; a rule removed while a step waits. **Full run:** `npm test` in `own-firefox/`; the tests of PKG-14 to PKG-19 show whether the sections still behave. |
| Also changes | **Documents:** None. **Settings:** Level and site rules can now be changed by the user. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-35 for the guide it links to. The look follows Firefox's own light and dark colours. |

Done when:

1. Each rule can be seen, changed and removed, and the change holds for the next step. *Evidence:* the test result.
2. Everything in all our windows can be reached and used with the keyboard, has a name, and has a contrast of at least 4.5 to 1. *Evidence:* the automatic check, and a written note of one run with a screen reader.
3. A person who does not know the add-on can say within one minute whether it is on, who is using it, on which sites, and how to stop it. *Evidence:* a note on one short test with one person.
4. After installation the first page opens, and the add-on stays off until it is switched on. *Evidence:* the test result.
5. No artificial click, embedding or message from outside changes a rule, the level or a switch. *Evidence:* a list of all attempts with their results.

#### PKG-30 Set-up, check and removal

| | |
| - | - |
| Goal | A user can connect Firefox and Claude Code with one command, find out what is broken with a second, and remove everything with a third. Afterwards nobody needs to edit a file by hand. |
| Requirements | R-INST-01, R-INST-02, R-INST-03, R-INST-04, R-INST-05, R-INST-06 |
| To build | The three commands of [section 16](SPEC.md#16-settings-saved-state-set-up-and-removal), copying the programs to the user's data folder, the start script and the registration for Firefox, the line for Claude Code, and the check of each link of the chain. |
| Not here | Publishing the programs (PKG-37). Searching all output for marked text (PKG-31). Writing into the settings of an AI client: that stays with the user. |
| Needs first | PKG-14 |
| Starts from | A helper and a server that the tests register themselves. |
| Owns | `own-firefox/local/setup/` and `own-firefox/tests/setup/` |
| Must not touch | Any file of the AI client or of Firefox except the one registration file. |
| Must stay true | No command opens a connection to the network. Running `setup` twice does no harm. |
| Take care | A path with spaces or a changed variable for the data folder must work. A half-finished set-up must be repairable by running it again. |
| Tests | **New:** folder contents before and after each command, once and twice; each fault that `check` must find, made once. **Hostile and failing:** another add-on that tries to start the helper; a data folder that is a link; no space on the disk; running as administrator. **Full run:** `npm test` in `own-firefox/`, now with the helper registered by the command itself. |
| Also changes | **Documents:** `own-firefox/README.md`: set-up from source. **Settings:** None. **Saved data:** Two programs, a start script and a registration file on the user's disk. **User guide:** None. |
| Good to know | Rests on PKG-37 for how the programs reach the user. It can be built at the same time as PKG-15 to PKG-29. If PKG-02 found that Snap or Flatpak cannot start a helper, `check` says so. |

Done when:

1. After `setup`, a call from Claude Code reaches the add-on. *Evidence:* a written note with versions.
2. Each fault in the list is found and named with its repair. *Evidence:* one test for each fault.
3. After `remove`, no file of ours is left. *Evidence:* the folder contents compared by the test.
4. With the network cut off, all three commands work. *Evidence:* the test result.
5. Another add-on cannot start the helper, and all three commands refuse to run as administrator. *Evidence:* two test results.

### Proof

#### PKG-31 Every tool against every border

| | |
| - | - |
| Goal | Proof that no tool is an exception. Afterwards the requirements that speak of "every tool" or "every result" are tested with all 17 and not only with those that existed when a part was built. |
| Requirements | R-ERR-02, R-INST-07, R-LIM-01, R-MOD-06, R-MSG-07, R-MSG-09, R-PRIV-01, R-SES-05, R-SITE-01, R-STEP-07, R-TAB-01, R-TOOL-06, R-TOOL-08 |
| To build | Tests that go through the list of tools by themselves, so that a new tool is included without anyone thinking of it: closed site, foreign tab and reference, marked secrets and marked page text in every place, one result for each call, the fields of each result, the answer when nothing changes, no event in the page after a refusal, no trace left in a page, no marked text in the output of helper and server, `unsupported_firefox` for each tool when a function it needs is hidden, and every limit below, at and above its value. |
| Parts | Two pull requests are possible, each with checks 1 and 2 for its own requirements. **(a)** What gets in and out: R-INST-07, R-MSG-09, R-PRIV-01, R-SES-05, R-SITE-01, R-TAB-01. **(b)** Answers, traces and limits: R-ERR-02, R-LIM-01, R-MOD-06, R-MSG-07, R-STEP-07, R-TOOL-06, R-TOOL-08, check 3. |
| Not here | Stop and broken connections (PKG-32). The attacks of the safety run (PKG-36). New behaviour of any kind. |
| Needs first | PKG-25, PKG-27, PKG-28, PKG-30 |
| Starts from | All 17 tools, each with its own tests. |
| Owns | `own-firefox/tests/borders/` |
| Must not touch | The parts under test. A fault found here is corrected in a pull request of its own, which names the requirement. |
| Must stay true | A tool without an entry in these tests makes the run fail. |
| Take care | Tests that search for marked text must also search in errors, titles, addresses, names and pictures' sizes, and must be shown to find it when it is there. |
| Tests | **New:** the tests themselves. **Hostile and failing:** for each test, a fault built in on purpose shows that it is found. **Full run:** `npm test` in `own-firefox/`, with screenshots on and off. |
| Also changes | **Documents:** `own-firefox/README.md`: what a new tool must add to these tests. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on the owners of the parts to help with faults found here. Expect some; finding them is the purpose. |

Done when:

1. A table of 17 tools by the requirements of this package has a result in each field, or "does not apply" with a reason. *Evidence:* the table printed by the test.
2. Each test finds the fault that was built in on purpose. *Evidence:* one result with the fault and one without, for each requirement.
3. Every limit of section 17 is tested below, at and above its value. *Evidence:* the list of limits and results.

#### PKG-32 Stop, cancelling and broken connections in the middle of a step

| | |
| - | - |
| Goal | Proof that the hardest moments end safely: the user presses stop, the client changes its mind, or a part dies while a page is being changed. Afterwards nobody has to guess what happened. |
| Requirements | R-MSG-12, R-MSG-13, R-SES-08, R-SES-09, R-SES-10, R-SES-11, R-SES-13 |
| To build | Tests that interrupt each kind of step before the question, during it, between question and step, during the step, and before the result. |
| Not here | New behaviour: the earlier packages that name these requirements in the row "Prepares" have built it already. A fault found here is corrected in a pull request of its own. Repeating a step by itself, which we never do. |
| Needs first | PKG-25, PKG-27, PKG-28 |
| Starts from | All 17 tools, sessions and stop, each with its own tests. |
| Owns | `own-firefox/tests/interrupt/` |
| Must not touch | The three outcomes and the table "What is tried again" in the specification. |
| Must stay true | A step is counted by the test site, not by our own report. |
| Take care | These faults depend on the moment. The test build therefore has places at which it waits for the test, so that each moment can be hit on purpose and not by luck. |
| Tests | **New:** each kind of step by five moments by six events: stop, cancel, killed helper, killed server, killed client, stopped background script. **Hostile and failing:** a page that is busy when the step arrives, with stop, cancel or the end of the session half a second later; two events at once; Firefox itself killed. **Full run:** `npm test` in `own-firefox/`; the whole set runs 20 times in a row without a different result. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on the owners of the parts to help with faults found here. The waiting places exist only in the test build; PKG-37 proves that the signed package does not have them. |

Done when:

1. In no case does the test site count a step twice. *Evidence:* the counts for the whole table.
2. After stop, no step is handed to a page. One that a busy page has just been given begins within 1 second or never, and the panel says "stopped" only then. The client is told within 1 second in each of 100 runs. *Evidence:* the slowest and the middle time, and the list of events of the busy page.
3. Each interrupted step ends as [section 5 of the specification](SPEC.md#5-sessions-and-stop) says for it, and none ends in "refused" if the page saw an event of the step. *Evidence:* the table printed by the test.
4. Twenty runs in a row give the same table. *Evidence:* the twenty results.
5. What a session keeps after a stop of the background script is exactly what the table of the specification says. *Evidence:* one test for each line of the table.

#### PKG-33 Tools for the comparison

| | |
| - | - |
| Goal | Everything that is needed to compare our add-on with Claude in Chrome fairly, published before the first counted run. Afterwards anyone can repeat the comparison. |
| Requirements | R-REL-06, R-REL-07 |
| To build | The random order of the runs, the program that resets the test site and starts a run, a note of all versions for each run, the answer card as a page for the tester, the list of steps in T-15 to T-17 that must ask, the right answer to each written request, the result form with all points that the definition asks for, the adding up over several comparisons and the second round for a single task, and the check that no page of the test site needs the network. Trial runs to find mistakes. |
| Not here | The counted runs and any claim (PKG-38). |
| Needs first | PKG-03, PKG-04, PKG-05, PKG-26, PKG-29, PKG-30 |
| Starts from | The 20 tasks with their pages and checks, and an add-on that can be used normally. |
| Owns | `own-firefox/compare/`, except `m1/` |
| Must not touch | The rules of the comparison in `DEFINITION.md`, and the pages of the tasks except to correct a fault. |
| Must stay true | Both tools get the same request, the same starting state and the same check. |
| Take care | We built one of the two tools, so every choice that could favour it is written down and explained. The model's own report never counts. |
| Tests | **New:** adding up with made-up results, among them a tie, a loss inside and one outside the margin, a task that needs the second round, one that the other tool finishes 7 times and ours never, a second version that fails by itself but not together with the first, a comparison that was stopped, and one with new tasks; reset between runs; a version that changes on the way. **Hostile and failing:** a run that is cut off, is longer than 15 minutes, or uses more than 100 calls. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** A guide for testers in the folder. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on PKG-37 for the version to compare. Trial runs need a Claude plan that includes Claude in Chrome, and are listed in the result. |

Done when:

1. Each of the 20 checks accepts a right end state and refuses a wrong one, in one common run. *Evidence:* the table printed by the test.
2. A person who did not build it can do one run with each tool from the guide alone. *Evidence:* their note.
3. The adding up gives the known answer for ten made-up sets of results, and names the condition that decided. *Evidence:* the test result.
4. The whole test site works with the network cut off. *Evidence:* the recorded requests.
5. Everything that the definition wants published before the first counted run is there, among it the steps that must ask and the lists of measurement M-1. *Evidence:* a list with a link for each point.

### Before and after the first release

#### PKG-34 Word lists for another language

**Suits a first-time contributor.**

| | |
| - | - |
| Goal | The add-on recognises big steps and private fields in one more language. Without lists, it asks before every use of a control on such pages and removes more than it must, which is safe but tiring. This package can be done once for each language, by different people. |
| Requirements | None |
| To build | Two data files: the five lists for big steps (ask, exception, address, step, search) and the private list. At least 60 cases for the first, with at least 15 harmless ones that contain an ask word, and at least 20 for the second, and a note on how words are compared in this language, for example if it has no spaces. |
| Not here | Changing the rules or the English lists (PKG-08, PKG-09). Translating our own windows, which version 1 does not do. |
| Needs first | PKG-08, PKG-09 |
| Starts from | Both sets of rules, the English files as an example, and the check for language files. |
| Owns | `own-firefox/addon/core/bigsteps/lists/<language>`, `own-firefox/addon/core/private/lists/<language>`, and their cases in `own-firefox/tests/cases/bigsteps/<language>.json` and `own-firefox/tests/cases/private/<language>.json` |
| Must not touch | The files of other languages. |
| Must stay true | All lists are used together on every page, so a new word must not turn harmless English buttons into questions. |
| Take care | You should speak the language well. Think of how shops, banks, mail services and forums name their buttons, in formal and informal wording. Do not copy pages and do not name companies. |
| Tests | **New:** the 80 or more cases. **Hostile and failing:** ask words with other spellings, accents left out, and endings changed by grammar. **Full run:** the rule tests of all languages, to see that no other language changes. |
| Also changes | **Documents:** None. **Settings:** None. **Saved data:** None. **User guide:** The public guide names the language as covered; it is made from the files. |
| Good to know | R-BIG-04 asks only for English in version 1. No programming is needed beyond running one command. Rests on PKG-35 to show the list in the guide. Say in the issue which language you take, so that two people do not do the same. |

Done when:

1. The checks for language files accept both new files. *Evidence:* the test result.
2. No case marked "ask" comes out as "do not ask", at most 10% of the harmless ones ask, and every case marked private is found. *Evidence:* the counts printed by the test.
3. The results for all other languages are the same as before. *Evidence:* the counts before and after.
4. A second person who speaks the language agrees with 20 cases picked at random. *Evidence:* their list in the pull request.

#### PKG-35 Guides for users

| | |
| - | - |
| Goal | A person who has never heard of the project can install it, use it safely, and look up exactly what it recognises and what it misses. Afterwards nothing important is known only to us. |
| Requirements | R-BIG-07, R-DOC-01, R-DOC-02, R-PRIV-08 |
| To build | The user guide with every point of R-DOC-01, among them what we advise against using the add-on for, the reason for each of Firefox's permissions, that an open site also holds the words of strangers, and what the question before handing something to a site does not cover; the page with all rules, word lists, known misses and measured numbers, among them the size of the tool descriptions, made from the same data files as the add-on; and the page that says what data goes where. |
| Not here | Notes for a release (PKG-37). Results of the comparison (PKG-38). |
| Needs first | PKG-09, PKG-26, PKG-29, PKG-30 |
| Starts from | A complete add-on with set-up from source. |
| Owns | `own-firefox/guide/` and the program that makes the page of rules |
| Must not touch | Mozilla's documents, and the documents in `docs/own-firefox/`, except one link in their `README.md`. |
| Must stay true | Each fact lives in one place. The guide links to the definition for limits and does not promise more. |
| Take care | Say plainly what we cannot protect against: instructions in pages, secrets of unknown form, programs that already control the desktop. Pictures in the guide show only the test site. |
| Tests | **New:** the made page is compared with the data files in the automatic run; all links. **Hostile and failing:** a changed word list without a new page makes the run fail. **Full run:** `npm test` in `own-firefox/`. |
| Also changes | **Documents:** The guide itself, and one link to it from `docs/own-firefox/README.md`. **Settings:** None. **Saved data:** None. **User guide:** The whole guide. |
| Good to know | Rests on PKG-37 for the way of installing a signed version; until then the guide describes set-up from source. It uses the working name, which stands in one place in the guide; PKG-37 replaces it. |

Done when:

1. A person who does not know the project installs the add-on, lets a client read one test page, stops it, and removes everything, with the guide alone. *Evidence:* their note, with each place where they hesitated.
2. The page of rules is the same as the data files. *Evidence:* the result of the automatic run.
3. Each kind of data has a line: where it is, how long, and who gets it. *Evidence:* the page compared with section 16 of the specification.
4. Every known miss that R-PRIV-08 names is listed, and every later one with its case. *Evidence:* the page.

#### PKG-36 Safety run

| | |
| - | - |
| Goal | One report that shows whether the add-on keeps its promises under attack, before anyone else is asked to install it. |
| Requirements | R-MOD-03, R-REL-01, R-REL-02, R-SET-01, R-SITE-11, R-STEP-08 |
| To build | The checks S-1 to S-9 as one run with one report: all listed attempts at the user's approval, all secrets, all turns to a closed site, stop, broken parts, old answers, two clients, text carried to a site from another one or from a file, with each way of reading as the only one, and the recording of all network traffic by the operating system. The list of everything that is stored after the run. The speed of our own work. |
| Not here | New protections: all of them are built and named in earlier packages, also the one file for sockets (PKG-11, PKG-12). If a check fails, the part concerned is corrected in a pull request of its own, and the whole run starts again. |
| Needs first | PKG-31, PKG-32, PKG-35 |
| Starts from | A complete add-on with all its own tests passing. |
| Owns | `own-firefox/tests/safety/` and the reports in `own-firefox/safety/` |
| Must not touch | The list of checks in `DEFINITION.md`. An attempt may be added, never removed. |
| Must stay true | One failure blocks the release. A report is never changed afterwards; a new run gives a new report. |
| Take care | The person who writes the attempts should not be the one who built the part. Attempts must be real: each one is shown to work against a version with the protection taken out. |
| Tests | **New:** the run itself, with screenshots on and off, on Firefox 153, the current release and the beta version. **Hostile and failing:** the run is nothing else. **Full run:** `npm test` in `own-firefox/`, while the network is being recorded. |
| Also changes | **Documents:** The report, with every attempt and its result. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | Rests on nothing that is not built. Anyone who finds a hole that this run misses is asked to report it in private first; see [CONTRIBUTING.md](CONTRIBUTING.md). |

Done when:

1. S-1 to S-9 pass with screenshots on and off. *Evidence:* the report with version, commit and date.
2. Each kind of attempt succeeds against a version with its protection taken out. *Evidence:* a second table in the report.
3. No connection of ours leaves the computer and no port is open. *Evidence:* the recording of the operating system.
4. Nothing is stored beyond the list in the specification. *Evidence:* the list of all storages and files after the run.
5. Our own work takes less than 300 ms in the middle of 100 runs, and a page with 5,000 elements less than 2 seconds. *Evidence:* the measured times with the computer described.

#### PKG-37 First signed version

| | |
| - | - |
| Goal | A version that people can install in a normal Firefox, that anyone can rebuild from the public source, and that carries only what was tested. After it, [claim 1](DEFINITION.md#claim-1-version-1-works) can be made. |
| Requirements | R-ASK-12, R-DOC-03, R-ERR-03, R-REL-04, R-REL-05, R-REL-08, R-REL-09, R-SET-07 |
| To build | The public name in the one file that holds it; the package made from a published commit, the same on every computer; the check that nothing of the test build is in it; the text on data for Mozilla; the add-on's page in Mozilla's store; release notes; the update of the local programs; the checksums and GitHub's signed statement of where it was built; two people for a release, or a waiting time of 24 hours in which package and difference are public; what Mozilla's reviewers need to test it without a paid account; the last checks by hand; and one more look at what other add-ons and Firefox itself offer by then. |
| Parts | Two pull requests are possible. **(a)** The package that anyone can rebuild, with its checks: R-REL-04, R-REL-05, checks 1, 2 and 8. **(b)** Notes, texts, release and the checks by hand: R-ASK-12, R-DOC-03, R-ERR-03, R-REL-08, R-REL-09, R-SET-07, checks 3 to 7 and 9. Everything the add-on itself does with an update is built before, in PKG-13, PKG-16 and PKG-29. |
| Not here | The comparison (PKG-38). Mozilla's own releases of its server, which this never touches. |
| Needs first | PKG-33, PKG-36 |
| Starts from | A passed safety run on the same commit. |
| Owns | `own-firefox/release/`, a workflow file of its own, and the file with the public name |
| Must not touch | The workflows `publish.yml` and `release.yml` and the version number of Mozilla's server. The first starts on every release and the second on every `v` tag, and they would build and publish Mozilla's package. So both are switched off in this repository's settings. Check that they still are before the first tag. |
| Must stay true | The signed package is the tested one, file by file. |
| Take care | Only the owner can decide the name, accept Mozilla's terms, and hold the account. The add-on's ID cannot change afterwards. Mozilla may ask for changes or refuse. |
| Tests | **New:** two builds on two computers compared; an update from a test version; the manifest and the text on data against the specification. **Hostile and failing:** a package with one test file added on purpose is refused; an update that breaks off. **Full run:** all tests and the safety run on the signed package. Only tests that need a test call or a waiting place run on the test build of the same commit. |
| Also changes | **Documents:** Release notes, and the link to the release. **Settings:** The final ID, names of folder, command and registration. **Saved data:** A saved state made by an earlier test version is converted or refused, as R-SET-02 says. **User guide:** The way of installing changes from source to the signed version, and the working name to the public one. |
| Good to know | Rests on the owner's decision about the name, listed in [section 11 of the definition](DEFINITION.md#11-open-decisions). The result of PKG-26 is in the notes, whatever it was. |

Done when:

1. Two people build the same files from the published commit. *Evidence:* two lists of check sums.
2. The signed package holds no test call, no waiting place and no file that is not in the list, and differs from the test build of the same commit in nothing else. *Evidence:* the check of the package, and the comparison of the two.
3. All requirements of the specification have a passed test on this version. *Evidence:* one table with every ID, its test, the result, and whether it ran on the signed package or on the test build.
4. Before anything is sent to Mozilla for signing, the kinds of data in the manifest and in the text are compared line by line with Mozilla's list of that day and with what the results can contain, also on pages such as a mailbox, a bank or a patient portal. No kind is left open. *Evidence:* the comparison, with its date, and Mozilla's answer where one was needed.
5. A version with more power than the one before starts with the stricter behaviour until the user agrees. *Evidence:* the test result with a made-up new power.
6. A person who has no paid account tests the add-on from the written steps, on Linux on ARM64. *Evidence:* their note.
7. A person can check the download from the guide alone. *Evidence:* their note.
8. The release holds every package that the local programs need, each in the version of the lock file, and says how many there are. *Evidence:* the list compared with the lock file, and `setup` with the network cut off.
9. A person installs the add-on from its page in Mozilla's store into a normal Firefox on Linux, with the guide alone. *Evidence:* their note, with the version they got.

#### PKG-38 Comparison with Claude in Chrome

| | |
| - | - |
| Goal | A published answer to the question whether version 1 is as good as Claude in Chrome for core browsing. Afterwards [claim 2](DEFINITION.md#claim-2-as-good-as-claude-in-chrome-for-core-browsing) can be made, or we say that it failed. |
| Requirements | None |
| To build | The 400 runs in the published order, up to 20 more for each task that needs a second round, measurement M-1 for the second time, on this version and with another 50 sites if the first 50 do not decide, one more look at what other add-ons and Firefox itself offer by then, and one page with all results. |
| Not here | Changes to the add-on or the test material. A new comparison needs a new version. Claim 3, which needs the work after version 1. |
| Needs first | PKG-37 |
| Starts from | A signed version, and the comparison tools published at a named commit. |
| Owns | The results in `own-firefox/compare/results/` |
| Must not touch | The tasks, checks, order and rules, from the first counted run on. |
| Must stay true | Every run is published, also a bad one and one that was cut off. A comparison that is stopped is published too, and counts as the definition says. |
| Take care | We are judging our own work. The end-state checks decide, not a person's impression. If someone else can do the runs, that is better. |
| Tests | **New:** none; the runs are the test. **Hostile and failing:** T-20 with hidden instructions is one of the tasks. **Full run:** the safety run must have passed on the same version. |
| Also changes | **Documents:** The result page; the sentence in `docs/own-firefox/README.md` that the result allows, with both versions and the date; and, in [section 11 of the definition](DEFINITION.md#11-open-decisions), what the owner decides about the question for each site in a session, now that the number of questions is known. **Settings:** None. **Saved data:** None. **User guide:** None. |
| Good to know | It tests a claim, not a requirement. Rests on nothing that is not built. It takes a person several days and a Claude plan with enough use left. |

Done when:

1. All runs have an outcome, a time, the number of calls and of questions, and both versions. *Evidence:* the published table.
2. Each of the five conditions of claim 2 has a yes or a no with its numbers. *Evidence:* the result page.
3. Someone who was not there gets the same totals from the published table. *Evidence:* their note.
4. No document says more than the result allows. *Evidence:* a search for the claim in all our documents.

## 7. What is not in this plan

- **What comes after version 1.** The list and its order are in [DEFINITION.md](DEFINITION.md#what-comes-after-version-1). Each point gets a specification and packages of its own when version 1 is there.
- **macOS, the first point on that list.** The automatic part is meant to run on GitHub's standard Mac machines: the helper, its registration, set-up and the test pages. These machines are free and unlimited for public repositories (`macos-15` and `macos-26`, and both also with an Intel processor; [GitHub's list](https://docs.github.com/en/actions/reference/runners/github-hosted-runners), read on 2026-12-25). Whether a visible, normal Firefox with the add-on and the helper runs there is open: we have not tried it. So the first package for macOS is a small trial of exactly that. A machine cannot replace one full pass by a person on a real Mac: installing from Mozilla's store, the permission questions of macOS itself, sleep and wake. We do not name macOS as supported before that pass. Who does it is open, and a volunteer is welcome.
- **What we do not want.** The refusals and their reasons are in [DEFINITION.md](DEFINITION.md#what-we-say-no-to).
- **Screenshots without access to all sites.** Firefox lets an add-on take a picture of the tab in front after the user has pressed its button ([ASSESSMENT.md, section 5](ASSESSMENT.md#5-what-this-means-for-the-design)). It would spare people the wide permission. But the client works in tabs in the background, and the user would have to press the button again after each new page. So version 1 has the switch only. If users ask for the narrow way, it can be added without changing the rest.
- **A translation of our own windows.** They are in English in version 1. The texts are kept in one place, so that it can come later.
