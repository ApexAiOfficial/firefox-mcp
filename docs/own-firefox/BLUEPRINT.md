# Blueprint

> **Draft for review.** This page describes a planned design. The add-on is not built.

This page says which parts we will build, what each one may do, how they work together, where trust ends, and why we chose this shape. What version 1 must do is in [DEFINITION.md](DEFINITION.md). Exact messages, limits and timings are in [SPEC.md](SPEC.md). "P-" numbers are the experiments in [ASSESSMENT.md](ASSESSMENT.md#4-experiments).

## 1. The design in one minute

```mermaid
flowchart LR
  subgraph FF["The user's Firefox"]
    subgraph ADDON["The add-on"]
      CORE["Core<br/>decides everything"]
      UI["Own windows<br/>questions, status, stop"]
    end
    PS["Page script<br/>in one allowed page"]
    PAGE["Web page"]
  end
  H["Helper<br/>passes messages on"]
  S["Our server<br/>offers the tools"]
  C["AI client<br/>for example Claude Code"]
  U(["User"])
  C <-->|"MCP over standard input and output"| S
  S <-->|"private local socket"| H
  H <-->|"Firefox native messaging"| CORE
  CORE <--> UI
  CORE <-->|"one step at a time"| PS
  PS <--> PAGE
  U --> UI
  U --> C
```

The AI client starts our server and calls a tool, for example "click this button". The server passes the call to the helper, and the helper passes it to the add-on. **The add-on's core decides.** It checks that the session was accepted, that the tab belongs to that session, that the user allows the site, and whether this step needs a question. Only then does it place a small script in that one page, which carries out that one step. The answer goes back the same way. Private fields are removed in the page and checked for again in the core before anything leaves the add-on.

**The pattern** is one gatekeeper with simple messengers around it. Everything that decides sits in one place that neither the page, the AI model nor the client can reach. The two local programs only carry messages, so a fault in them can break the connection but cannot open a site.

**What forces this shape:**

- A Firefox add-on cannot listen for connections. It can only start a registered local program and talk to it. So something outside Firefox must wait for the AI client.
- Claude Code starts one local MCP server for each of its sessions. Firefox starts one helper for each connection (P-19). The two are started by different programs, so they are two programs that must find each other.
- Firefox may stop the add-on's background script at any time (P-20). What must survive cannot live only in its memory.
- Firefox add-ons lack the debugger interface through which Chrome extensions send input. Their clicks and keys generally do not count as a real user's action (P-02), although Firefox marked the text it inserted for us in a plain field as trusted (P-04). The design must report honestly that a step may have been ignored.

## 2. What belongs to the system

| We own | We do not own |
| - | - |
| The add-on, the helper and our server | Firefox, and what it allows add-ons to do |
| The rules: who may do what, on which site, and when to ask | The AI client, its model, and what it does with the results |
| The list of actions on the user's computer | What the AI client sends to its provider |
| The test site and the comparison tools | The web pages, and what they do with a click |
| The set-up and removal commands | Mozilla's server in the same repository |

**What comes in:** tool calls from the AI client, content from pages the user allowed, and answers from the user.

**What goes out:** tool results to the AI client, and steps in allowed pages. Nothing else. None of the three parts opens a network connection. Pages load over the network as they always do, in Firefox.

## 3. Who takes part, and how far we trust them

| Who | Trusted to | Not trusted to |
| - | - | - |
| The user | Decide everything | |
| The add-on's core and own windows | Enforce the rules | |
| Firefox | Keep add-ons, pages and sites apart, and enforce site permission | |
| The helper and our server | Carry messages unchanged, and keep the connections of several clients apart | Decide anything. The core checks their messages as if they came from a stranger |
| The AI client and its model | Ask for steps | Say what the user wants, answer a question, or describe itself truthfully |
| A web page, also an allowed one | Nothing | Anything. Its text, its labels and its behaviour may be hostile |
| Other programs run by the same user | | We cannot keep them out. See [TH-08](#6-threats-and-answers) |
| Other users of the computer | Nothing | They must not be able to connect |
| Maintainers and contributors | Propose and review changes in public | Ship something that is not built from a published version of the code |

## 4. The parts

Each part has one job. No job has two owners.

| Part | Job | It never |
| - | - | - |
| **Core** (the add-on's background script) | Holds sessions, site rules, Firefox's site permission and questions. Checks every step. Answers for everything that leaves the add-on, and therefore checks for private fields a second time. Writes the list of actions | Trusts a check made somewhere else |
| **Page script** | Lives in one allowed page, only while it is needed there. Reads, or carries out one step, and reports what changed. Takes out private fields before it reports | Holds a permission, or talks to anyone but the core |
| **Own windows** (question window, status panel, settings) | Show the user what is going on, and take the user's answers | Show text from a page as if it were ours |
| **Helper** | Started by Firefox. Waits for our servers on this computer and passes messages to the core and back. Refuses a message that is too large or has no valid outer form, because one such message would cut the connection for all clients (P-17) | Changes or stores a message, or looks at what it asks for |
| **Our server** | Started by the AI client. Describes the tools, passes calls on, and turns results into the form the client expects | Holds a permission, or answers for the user |
| **Set-up command** | Puts the two local programs in their place, registers the helper with Firefox, checks the set-up, and removes all of it again. Shows the lines that add our server to Claude Code and take it out | Changes the AI client's settings by itself |
| **Test site and comparison tools** | Give everyone the same pages and the same way to check the result | Ship with the add-on |

### Who keeps what

| What is kept | Owner | How long |
| - | - | - |
| Whether the add-on is on or off | Core | Until the user changes it, or presses stop. It survives a restart of Firefox |
| Settings, and site rules "always" and "never" | Core | Until the user changes them or removes the add-on |
| Accepted sessions, each with its secret mark, its tabs and its site rules | Core | Until the session ends, Firefox closes or the add-on restarts (P-27). No session lasts longer than half a day ([BD-24](#9-decisions)). It survives a stop of the background script |
| Which sites a session has read, and to which sites the user lets it hand something | Core | Until the session ends |
| Firefox's permission for a site | Firefox holds it. The question window asks for it, from the user's click, because Firefox refuses the background script (P-09). The core gives it back | See [the two locks](#the-two-locks) |
| The list of actions | Core | Until Firefox closes, the add-on restarts, or the user clears it. It outlives the end of a session and stop, so that the user can read it afterwards |
| A waiting question, a step in progress | Core | Seconds or minutes. If the background script stops, the question is void and the step counts as unknown |
| References to elements in a page | Page script | Until that page is left |
| Which server belongs to which connection | Helper | While connected |
| The secret mark of its own session, in memory only. Nothing about pages, sites or users | Our server | Until it ends |

### The two locks

A site is open only if our rule **and** Firefox's permission for it say so. The core keeps the two together:

| The user's answer | Our rule | Firefox's permission for the site |
| - | - | - |
| Once | Ends with that step | Given back right after the step |
| This session | Ends with the session | Given back when the session ends |
| Always | Until the user removes it | Given back when the user removes the rule |
| Never | Until the user removes it | Given back at once |

- It is kept longer only if another rule still needs it. When the background script starts, it gives back every single site that no rule needs.
- The permission for all sites belongs to the screenshot switch alone. It stays while the switch is on and is given back when the user turns it off. If the user grants it in Firefox's own settings instead, the switch stays off, no pictures are taken, and the settings page shows the difference.
- **If the two disagree, the site is closed.** That happens, for example, when the user withdraws the permission in Firefox's own settings. The next step on that site asks again.
- **The second lock has three gaps.** Firefox's permission knows neither ports nor containers, so two ports of one computer share it. When the user turns on screenshots, it covers all sites, and then only our rule keeps the others closed. And Firefox tells our add-on the title and address of every tab, also on closed sites, because without the permission `tabs` the core could not know which site a tab shows. Only the part that keeps the tabs reads them, and of a closed site nothing but the name of the site goes on. Leaving out the frames of closed sites is the core's own duty at all times, also when Firefox would do it.

## 5. How it works

| ID | What happens | Starts with | Steps | Ends with |
| - | - | - | - | - |
| FL-01 | **Set-up** | The user installs the add-on and runs the set-up command | The command puts the two programs in place, registers the helper with Firefox and shows the line for Claude Code. Firefox asks the user's consent to the kinds of data that the add-on names ([R-SET-07](SPEC.md#16-settings-saved-state-set-up-and-removal)) when it is installed. The add-on explains in its own page what it can do, and is then switched on by the user | The add-on is on, and no site is open. If the user declines Firefox's consent, the add-on is not installed or stays off |
| FL-02 | **New session** | The first tool call of a client | The core asks the user in Firefox whether to accept this client, and names the sites with an "always" rule, which the yes opens to it. If yes, the server gets a secret mark that stands for this one session. The marked group appears with the first tab | An active session with no site open and no tab. If no, the client is told |
| FL-03 | **Allowing a site** | A step on a site without a rule | The core asks: once, this session, always or never. A yes in our window is followed by Firefox's own question, unless the user has given Firefox's permission before | The step goes on, or the client is told that the site is closed |
| FL-04 | **Reading** | A read call | Checks, then the page script reads. Private fields are removed in the page and checked again in the core. If it is not clear whether a value is private, it is left out. Parts from closed sites are left out and named | Marked page content, and what is missing |
| FL-05 | **Acting** | A click, typing or similar | Checks. Before the client hands something to this site for the first time, or enters text of its own after it has read another site, the question of [BD-23](#9-decisions). Only then is the element brought into view, because the page can notice that. If it is a big step, a question that shows exactly this step and what stands around it. Then the core checks again that page, element, surroundings and rule are unchanged. One step. Then it looks at what changed | One of the [three outcomes](#the-three-outcomes-of-a-step) |
| FL-06 | **Going to an address** | A navigation, or a click on a link | If the target is known, the core checks its site **before** anything loads. An address can carry text, so it can need the question of [BD-23](#9-decisions). It can also do something by itself, such as delete or confirm, so the rules for big steps look at it too. In a tab that the user handed over, it asks first if text was entered in the page that would be left. After the load it checks the site that was really reached | Refused, if the site was closed before anything loaded. Otherwise done: with the page, or, if a redirect led to a site that stays closed, with only the name of that site. The visit has then happened, but nothing was read |
| FL-07 | **Screenshot** | A screenshot call, if the user turned it on | The page script measures private fields and parts from closed sites. The core takes the picture, covers them, and has them measured again. If something moved, it starts over a few times, then gives up | A covered picture, or an honest failure. Whenever screenshots are turned on while the add-on was started without that permission, the add-on restarts, because Firefox offers the function only after that (P-13). This ends running sessions, and the switch says so |
| FL-08 | **Handing over a tab** | The user presses "share this tab", or drags a tab into the group | "Share this tab" is itself the user's answer. A tab that was dragged needs a yes in our window, because another add-on could have moved it (TH-18). The tab then belongs to that session, and its site still needs a rule | One more tab in the session. Without a yes, a dragged tab is taken out of the group again |
| FL-09 | **Stop** | The stop button in Firefox | The core refuses all new steps at once, drops waiting questions, ends all sessions, and tells the clients. A step already in a page cannot be called back. One that was handed to a busy page begins within 1 second or never, and only then does the panel say "stopped" | The add-on is off until the user switches it on |
| FL-10 | **Lost connection** | The connection to a server ends without a goodbye | Steps in progress count as "unknown". Nothing is repeated. The core waits a short time. Only a server that shows the secret mark of the session takes it up again. Any other server is a new one and needs a new question (FL-02). When the time is over, the session ends (FL-11) | An honest error, never a second click |
| FL-11 | **End of a session** | The server says goodbye because the client closed, the waiting time of FL-10 is over, the session is too old, or the user ends it | Its access, its secret mark and its session rules end. Its tabs stay open, without the visible mark | The user's Firefox as it was, plus the tabs |
| FL-12 | **Removal** | The user runs the removal command | The command unregisters the helper, deletes the two local programs, and shows the line that takes our server out of Claude Code. The user runs that line and removes the add-on. Firefox deletes the add-on's data | After these three steps nothing of ours is left but the downloaded release file, which the user deletes like any other |
| FL-13 | **Closing a tab** | A close call | A tab that the client opened is closed. For a tab that the user handed over, the core asks first | The tab is closed, or the client is told that the user refused |

**Every question can end in three ways: yes, no, or no answer.** Closing the window or not answering in time counts as "no". The client is told which of them it was.

### The three outcomes of a step

They are the ones promised in [V1-12](DEFINITION.md#what-is-in), and every part uses only these.

| Outcome | Means | Comes with |
| - | - | - |
| **Done** | The step was carried out, and something in the page or the tab changed | What changed, and whether the page was already changing before the step. Whether the step did what the user wants is for the client to judge |
| **Refused** | The step was not carried out | Who refused: the user, a rule, or the core because something was missing or had changed |
| **Unknown** | The step may have happened | Why: no visible change, a dialog is probably open, a lost connection, stop. The client is told to look before it tries again |

"No visible change" is never "done", and it does not prove that nothing happened: a click can send something without showing it.

### Which tabs belong to a session

A tab belongs to a session only while it carries the visible mark of that session. The one difference between the two: a tab that was put into the group carries the mark while the user is being asked, but the client cannot use or see it yet. Belonging never opens a site.

| What happens | Result |
| - | - |
| The client opens a tab | It joins |
| The client clicks a link that wants a new tab. Firefox opens nothing for our click (P-05), so the core opens it | It joins. From a tab in one of Firefox's containers the address opens in the same tab, because a new tab there would need one more permission |
| A page in a tab of the session opens a tab. Firefox names the tab it came from (P-26) | It joins, up to a limit. Beyond that it stays outside. This is so also when the user's own click in that page opened it: it comes from a page the session already uses, and its site is closed like any other. For closing and leaving, it counts as handed over, because the core cannot tell whose click it was |
| The user shares a tab, or confirms one that was dragged into the group | It joins, as a handed-over tab |
| A tab is put into the group and the user does not confirm it | It is taken out again and never belonged to the session |
| The user drags a tab out of the group, or takes it back in the status panel | It leaves at once. Later steps are refused |
| The group is dissolved | All its tabs leave. The session goes on without tabs |
| A tab is closed, by anyone | It leaves. A step in progress there counts as unknown |

### The life of one step

```mermaid
sequenceDiagram
  participant C as AI client
  participant S as Our server
  participant H as Helper
  participant K as Core
  participant U as User
  participant P as Page script
  C->>S: click "Send"
  S->>H: call
  H->>K: call
  K->>K: session, tab, page, site rule
  K->>U: big step: show exactly this step
  U->>K: allow once
  K->>K: is everything still the same?
  K->>P: click this element in this page
  P->>P: remove private fields
  P->>K: what changed
  K->>K: is the site still open? check for private fields again
  K->>H: result
  H->>S: result
  S->>C: outcome and what changed
```

## 6. Threats and answers

**What we protect:** the user's sign-ins and accounts, page content on sites that are closed, private fields, the user's unsaved work, the user's right to decide, and the user's files.

**The most important limit first.** An AI model can be misled by what it reads. We cannot prevent that. We limit what a misled model can do: closed sites stay closed, big steps need the user where our rules recognise them, and private fields are not handed out where our rules recognise them. On an open site, a misled model can do what the rules do not recognise.

### Where trust changes

| ID | Border | What crosses it | What is checked there |
| - | - | - | - |
| TB-1 | AI client to our server | Tool calls in, results out | Form of the call. Nothing is believed beyond that |
| TB-2 | Our server to the helper | The same messages | Only the same user of this computer can connect. Size and outer form, nothing else |
| TB-3 | Helper to core | The same messages | Everything: form, size, session, tab, page, site rule, question. This is where permission is decided |
| TB-4 | Core to page script | One step in, one report out | The page is still the same page. The report is treated as page content |
| TB-5 | Page script to web page | Reading and events | Runs apart from the page's own scripts, so the page cannot call it |
| TB-6 | User to own windows | Answers | Only real input by the user counts |
| TB-7 | Add-on to Firefox | Requests for tabs, scripts and pictures | Firefox checks its own site permission. That is the second lock, with [its gaps](#the-two-locks) |

### The threats

| ID | Threat | Our answer | What remains |
| - | - | - | - |
| TH-01 | A page contains instructions for the model | Closed sites, questions before big steps, no page scripts from the model. Page content is always handed over marked as page content | On an open site, every step that is not recognised as a big one runs without a question, except when the question of [BD-23](#9-decisions) comes first. That includes a big step that the rules miss (TH-06) |
| TH-02 | A page tries to allow itself or press our button | The question is a separate window that no page can open, embed or reach. Only real input counts. The add-on accepts no messages from pages | None known |
| TH-03 | The model is led to carry data to a site: from another allowed site, from the user's own files, which an AI client such as Claude Code can read with tools of its own, or hidden in an address or in the choice of a link | Every new site needs a question that shows the full address. For each site, the core asks once in a session before the client's first step there that the site can notice, because a text, an address and even the choice of a link can carry something. Reading does not ask. The question names the sites read. If the client reads another site later, the core asks again before the client enters text of its own on the first one, or opens an address there that no page offered. Each time it asks before a text or address that looks like a key, a card number, a long address, and an address that no page offered and that holds another address. Sending a form is a big step, and its target must be an open site | **After the yes, text from the sites it named and from the user's files can go to that site in any amount until the session ends.** By choosing links, a little can also go there from a site that was read later, because clicks do not ask again. A page receives text while it is typed, before anything is sent (P-01, P-03). The question makes the way visible. It does not check what moves, because a model can put the same thing in other words. Who wants more can turn on "ask before every change", also for a single site. "This session" is safer than "always". **Inside one site** nothing tells a private area from a public one. **A redirect** takes along what the address held, also to a closed site. The next such address on the same site then asks. **Opening the start page, going back or forward, loading again, and showing or closing a tab** do not ask, although the site can notice them. **The list of sites read starts empty with each session**, although the model may still know what it read before. Then the question comes, but cannot name those sites |
| TH-04 | A redirect, link, form, pop-up, frame or "back" leads to a closed site | Where the target is known, its site is checked before anything is sent. The site is checked again at every step, for the page and for each frame. A page that was reached but is closed cannot be read | The closed site still sees the visit itself and what the address held. A page that the add-on opens, or that an open site redirects to, also gets cookies that a link from another site would not bring (`SameSite=Strict`), if the add-on has Firefox's permission for it (P-29). So a closed site does not get them, unless Firefox's permission reaches further than our rule: while screenshots are on, if the user has granted all sites in Firefox's settings, or if the same host is open in another container or on another port. On an open site this protection of websites is missing, and the question of [BD-23](#9-decisions) stands in its place, except for the start page, back, forward, loading again and redirects |
| TH-05 | The page changes between question and action | A question covers one step, in one page, on one element, with one content, once. It shows the values of the form or the text around the element, for example the row with its price. Everything it showed is compared again right before the step | A page can change its behaviour without a visible change, or change something further away on the page |
| TH-06 | A page lies or is unclear: a button says "Next" and buys | Rules look at more than the label, for example the kind of form and fields, and the parts of an address. In forms and dialogs every button asks that is not known to be harmless. Everywhere, a control asks if it has no name, or if we have no word list for the language of the page or cannot tell which language it is. "Ask before every change" is available, for everything or for a single site | A button outside forms and dialogs whose name we do not know runs without a question. So does a wrong label that looks harmless, if the rest looks harmless too. A page with little text can name a wrong language. We measure how many such buttons our lists miss and publish it |
| TH-07 | Private data gets out: fields, text, addresses, titles, pictures | Removed in the page, checked again in the core. Pictures are covered. Addresses are cleaned. In a language for which we have no list of private words, wider rules hold. Rules and known misses are published | What no rule recognises. Private things that are not of the listed kinds, for example a diagnosis in an allowed web mail. In pictures: something that moves between measuring and the picture and is back in its place at the second measurement. Covering was tried only on a page that stood still (P-15) |
| TH-08 | Another program of the same user connects | Every new session is accepted in Firefox, for half a day at most, and site rules still apply. A program that connects while a session waits for its server gets nothing without the secret mark (FL-10), and it cannot guess the mark | A program with the user's rights can already read the Firefox profile and act as the user. It could also pretend to be our helper and be given the mark, or call itself "Claude Code" at the moment when the user expects that question. We do not claim to stop it |
| TH-09 | Another user of the computer connects | The connection point is private to the user, with no network port. If it cannot be made private, the helper refuses to run | None known |
| TH-10 | A project's settings file starts our server without the user noticing | The session question appears in Firefox, says what the client "calls itself", and lists the sites that the yes would open | The user can still accept without reading |
| TH-11 | Two clients mix | Tabs, session rules, questions and results belong to one session. The core checks this for each call | "Always" rules are shared by design, and the session question says so. The core relies on the helper to keep the connections apart. A fault there could mix two clients of the same user |
| TH-12 | A step runs twice after a broken connection | Each call has its own number. A step that may have happened is never repeated | The user may see "unknown" and must look |
| TH-13 | Many questions wear the user down, or a window appears under the pointer just as the user clicks | One question at a time. The buttons of each question wait a moment before they work, and none is preselected. What was refused twice in a row is not asked again in the session, and after five refusals in a row no question for a site, an address or a step comes at all, until the user lifts it. Questions for new sessions and for tabs have limits of their own. Stop is on every question | Habit. We publish how many questions a task needs |
| TH-14 | A page shows a fake copy of our question | A fake has no effect, because only our window counts. Our windows never ask for a password | A fake can still try to trick the user into something else |
| TH-15 | A page notices the add-on | No files of ours are readable by pages, and we leave no marks in the page | Pages can recognise artificial input. We do not hide it |
| TH-16 | A bad release or a poisoned library | The add-on uses no outside code at run time. The local programs use one library, whose further packages we count and publish. The versions of everything, build tools too, are fixed, and a change to them is reviewed like code. Each release is built from a published version of the code, so anyone can build it again and compare. The accounts that can publish need a second factor. No version gets a new power silently: the user has to agree first. Mozilla checks what we submit | A mistake that everyone misses, and a maintainer who acts in bad faith. While there is only one maintainer, a release waits a day in public, but nobody has to look at it in that time. Firefox asks the user when an update wants more permissions, not when its code behaves differently |
| TH-17 | A broken or huge message | Size limits on every border. The helper refuses a message that is too large before it reaches the connection that all clients share. Unknown forms are refused, not guessed | The connection of the one server that sent it |
| TH-18 | Another add-on pushes a tab into our group, or a page opens many tabs | A tab from elsewhere joins only with the user's confirmation. A tab opened from a tab of the session joins by itself, also after a click by the user, up to a limit, and its site is closed like any other | An add-on with access to all sites can read pages by itself |
| TH-19 | The list of actions reveals too much | It holds time, tool, site and outcome, but no page content. It is gone when Firefox closes, and is never sent | Someone at the user's unlocked computer |
| TH-20 | Unsaved work is lost because a tab is closed or left. Firefox did not show the page's own warning in our test (P-24), and closing a tab throws an open question of the page away (P-11) | In a tab that the user handed over, closing always asks, and leaving asks if text was entered in the page. So does replacing text that the client has not entered. In tabs that the client opened there is no question, but the result says that text was entered there | Work that a page keeps without a visible field. In P-24 nobody had typed with a real keyboard, and Firefox may behave differently after that |
| TH-21 | The user's files are read, or something is saved to the computer | Our tools cannot read files. Only web addresses can be opened, never `file:`. Using a link that is marked as a download, or opening its address, is a big step | The AI client may have tools of its own for files. What it reads there, it can hand to a site (TH-03). A page or server can start a download without marking it. Version 1 does not see that |
| TH-22 | The user has turned on screenshots, and our own rule has a fault | Our rules are checked in the same way with and without Firefox's permission for all sites, and all safety tests run in both states. Turning screenshots off gives the permission back | In this state one fault in the core can open every site. The switch says so |

### What we rely on without being able to prove it

- Firefox keeps pages, add-ons and sites apart, and enforces its own site permission.
- A page cannot produce input that Firefox marks as the user's in our own windows.
- The user's account on the computer is not already in someone else's hands, and no other program is pressing buttons on the user's desktop.
- The user reads the question before answering, at least for big steps.
- The AI client keeps results apart from the user's instructions. We mark page content, but the client decides how to use the mark.

This list and the two tables above are the whole threat model of version 1, as far as we know today. [SPEC.md](SPEC.md) turns every answer into requirements with tests.

## 7. When something fails

| What fails | How we notice | What the system does | State afterwards |
| - | - | - | - |
| Firefox is not running or the add-on is off | Our server finds no helper | Tells the client what the user can do | Waiting. The next call tries again |
| The helper is missing or cannot start | Firefox reports it, without saying why (P-16) | The status panel shows it and points to the check command | Off, visible |
| The helper crashes | The connection ends without a reason (P-18) | Steps in progress become "unknown". The core tries again quickly a few times, then once a minute, woken by a timer in Firefox | Connected again, with sessions taken up by the rule of FL-10. Or visibly broken |
| The background script is stopped | The helper ends with it (P-19), so the connection breaks as well. A timer, a start of Firefox or the user opening our panel starts it again, without memory (P-20) | It reads its stored state and connects again. Waiting questions are void, a step in progress counts as unknown | Sessions go on by the rule of FL-10, without an open step |
| A page does not react to a step | Nothing visible changes | Reports "unknown, no visible change", never "done" | Not known. The step may have had an effect that nobody sees |
| A page does not answer | A time limit. A click that opens a dialog does not return until the dialog is closed (P-25) | Reports "unknown", or "refused" if the step came too late to begin, and that a dialog may be open | Not known. The user can look |
| The page was left | The page's identity is no longer valid (P-10) | Refuses the step and says so | The step did not happen |
| The parts have different versions | They compare versions at the start | Refuse to work together, and name the part to update | Safe stop |
| A second Firefox wants to connect | The helper finds the first one | The second says that another Firefox is connected | The first goes on |
| A rule or check itself fails | An unexpected error in the core | Counts as "no" | Nothing is done |

## 8. Running it

- **Where it runs.** On the user's own Linux computer: the add-on in Firefox, and two small programs. Nothing is hosted.
- **Size.** One user, one Firefox, a handful of clients at once, one step at a time per tab. A step that needs a question runs alone.
- **What the user can see.** The mark on the tabs, the status panel, the list of actions, and a check command that explains a broken set-up.
- **What maintainers can see.** Nothing about any user. Problems reach us only when someone reports them. Our server writes errors to the AI client's log, the helper to Firefox's browser console, both without page content.
- **How the local programs get there.** The user downloads one release from this repository, once, and runs its set-up command. The command puts a copy into the user's own folder, and the AI client and Firefox start that copy. Nothing is fetched when a program starts, so the version cannot change unnoticed. An update is a new download and a new set-up.
- **Private windows.** The add-on tells Firefox that it does not run there, and Firefox then keeps it out.
- **Who does what.** The user keeps Firefox and the local programs up to date. The maintainers answer reports, run the tests against each new Firefox version, and publish security notices.

### What we depend on

| Depends on | Direction | If it fails or changes |
| - | - | - |
| Firefox's add-on functions | Both | The tests against each new Firefox version show it. A missing function switches off the tool that needs it, and the tool says so |
| Firefox's native messaging | Both | No connection, shown in the panel. Limits are in P-17 |
| The Model Context Protocol, and the official library for it | Both | We support the version the library supports, and check it with the reference client |
| Claude Code | Both | It is the reference client. Its limits on size and time shape our results |
| Mozilla's signing | Out | No signed version, no normal installation. Developers can still load the add-on for a session |
| Node.js | Runs our two programs | The set-up command checks the version. It is the one Mozilla's server needs too |

## 9. Decisions

| ID | We decided | Because | We rejected |
| - | - | - | - |
| BD-01 | Permission is decided only in the add-on | It is the one part that knows the real site and that the client cannot change | Checks in our server or in the client: they see only what they are told |
| BD-02 | Two local programs, joined on the same computer | Firefox and the AI client each start their own (P-19) | One program for both: neither would start it for the other. A permanent background service: one more thing to install, update and secure |
| BD-03 | A private local socket, no network port | Only the same user can reach it. Web pages cannot reach it at all | A port on the local machine: every local user, and with tricks a web page, could try it |
| BD-04 | No password for connecting | A program that could steal it can already act as the user. It would look like protection without being any | A secret in a file |
| BD-05 | The user accepts each new session in Firefox, and sees which sites that opens | A project's settings can start our server. The user should notice | Trusting the client's name, which it chooses itself. A code shown in client and window: only a program with the user's rights could pretend to be the client, and such a program can do more than that anyway (TH-08) |
| BD-06 | Two locks per site: our rule and Firefox's permission | If our rule has a fault, Firefox still refuses (P-07), except in [the gaps named above](#the-two-locks) | Asking Firefox for all sites at installation. It saves the user a question but removes the second lock for everyone. It stays the user's choice, together with screenshots |
| BD-07 | A site is one exact address: scheme, host and port. In another container of Firefox it is another site | "This shop" should not open "every shop on this host". In another container the user may be signed in as someone else. "Never" is wider on purpose: it covers the host with its subdomains, so that a no has no holes. Only for `localhost` and addresses made of numbers it covers the one port, because there each port is usually a project of its own | Whole domains and wildcards. Easier, but wider than most people expect. Can be proposed later |
| BD-08 | The page script is placed only when needed, only in the page meant | Other tabs stay untouched, and there is nothing to find in them | A script in every page from the start |
| BD-09 | Steps are tied to one exact document | Tab and address can stay the same while the page is another (P-10) | Checking the address only |
| BD-10 | Questions appear in a separate window of the add-on | A page cannot reach or cover it | A box inside the page: the page could imitate or cover it. The client's own question: the model's side would answer |
| BD-11 | Big steps are found by published rules. In forms and dialogs, unknown buttons ask. Elsewhere they do not | Anyone can read, test and improve the rules | A trained model: we have none, and it could not be checked by reading. Letting the AI model say which step is big: it may be misled. Asking for every unknown button: names of people, menus and colours would ask all day, and people who are asked all day stop reading (TH-13) |
| BD-12 | Private fields are removed in the page and again in the core. In doubt the value stays out | One rule can miss. The two look at different things | Only once |
| BD-13 | Screenshots are a separate choice, off at first | Firefox gives them only with access to all sites (P-13), and pictures show everything (P-15) | Always on. None at all: some pages can only be understood as a picture. Firefox's narrower permission for the tab in front: it begins with the user's click on our button, ends when another document is loaded, and does not reach tabs in the background |
| BD-14 | "Stop" ends everything and stays off | In doubt, one button must be enough | A pause per tab. Can be added, but must not replace it |
| BD-15 | Tabs stay open when a session ends | They may hold the user's work | Closing them, as other tools do in some cases |
| BD-16 | One Firefox at a time in version 1 | Choosing between several needs its own design, and a wrong choice would act in the wrong profile | Taking the first that answers, without a word |
| BD-17 | TypeScript for all parts, and Node.js for the local programs, as in Mozilla's server | One set of tools for contributors | A compiled helper: quicker to start, but a second language and one download per system |
| BD-18 | Our code sits in its own folder with its own dependencies and its own tests | Mozilla's updates merge without conflicts | Sharing Mozilla's source files. A separate repository: the fork is our public home |
| BD-19 | A returning server proves itself with a secret mark of its one session. The core makes it at random when the user accepts, and neither side writes it to disk | A crash of the helper should not cost the user a new question and the work so far | No return: safe, but each fault ends all sessions. Recognising the server by its name or connection: anyone could claim that |
| BD-20 | The local programs are downloaded once and copied to a fixed place | What runs is what the user installed, and starting them needs no network | Letting a package tool fetch them at each start: a connection to the outside, and a version that can change |
| BD-21 | Firefox's permission is given back as soon as our rule ends | Otherwise the second lock would stay open for every site the user ever allowed | Keeping it, which saves a second question after "once" |
| BD-22 | Typing into an open page asks no question at the normal level, except the one of BD-23, one for text that holds a card number or looks like a key, and one before it replaces text in a handed-over tab that the client has not entered | The user has opened the site, and a question for each text would be answered without reading | Asking each time. It stays available as the level "ask before every change" |
| BD-23 | In each session the user is asked for each site, before the client does anything there but read, open the start page, go back or forward, load again, or show or close a tab. The question names the sites read so far, and the yes holds for these. If the client has read another site since, the user is asked again, with that site named, before the client enters text of its own there or opens an address there that no page offered. The answer to the site question counts in the same way. An "always" rule does not replace the question | Text can come from another open site or from the user's own files, and none of the site questions names this risk (TH-03). It can move as text, in an address, or by choosing one of many links | No question: the way would stay invisible. One yes that also covers what is read later: given before anything was read, it would name nothing. Asking again before clicks too: a question after each change between two sites. Asking only when another site was read: something from a file would come without a word. Asking only before text and addresses: the choice of links would stay open. A question for each text: answered without reading. A question for each pair of sites: too many. Comparing what was read with what is typed: any other wording gets past it |
| BD-24 | A session ends by itself after some hours without a call, and after half a day at the latest | A yes from the morning should not work at night, when nobody is there | No limit. A question every hour: it would interrupt long work without need |

## 10. Known weak points of this design

- **Three parts can disagree.** Add-on and local programs are updated in different ways. They compare versions and refuse unsafe mixes, but the user may have to update by hand.
- **Rules by word lists are fragile.** They depend on language and will miss cases. We accept this because the rules can be read and tested, because unknown buttons ask in forms and dialogs, and because we measure how many they miss elsewhere.
- **Two questions for a new site.** Firefox asks once more after our own question, unless the user has given Firefox's permission for all sites. After "once" both ask again at the next step. We accept it for the second lock. How it feels, and whether our window comes to the front, must be tried early in a visible Firefox.
- **The question before something is handed to a site is coarse.** It comes once for each such site in a session, and again only before text or an address of the client's own, after it has read another site. For a new site it is part of the site question. For a site with an "always" rule it is one more question in every session in which the client does more there than read.
- **A window for each question interrupts.** We found no safer place for it.
- **The page can always tell** that a click is not the user's. Nothing in this design changes that.
- **One gatekeeper is one place for a serious mistake.** Therefore the core stays small and has the most tests. Firefox's own permission stands behind it, but not for screenshots, ports, containers, and the titles and addresses of tabs ([the two locks](#the-two-locks)).
- **Covering moving pages in pictures is unproven.** It was tried only on a page that stood still (P-15). If early tests show that it fails, screenshots of such pages will be refused.

## 11. What this design does not do

The refusals are in [DEFINITION.md](DEFINITION.md#what-we-say-no-to). In addition, the design has no plug-in system, no way for another add-on to connect, no remote access, and no hidden switch for developers in released versions. Precise mode is not part of it. If it is built, it needs its own blueprint.

## 12. How Mozilla's updates keep merging

- **All our code goes into one new folder**, `own-firefox/`, and all our documents into `docs/own-firefox/`. Our automatic tests get one workflow file of their own.
- **We change none of Mozilla's files:** no source, tests, scripts, workflows, documents or version number. Our front page is `.github/README.md`, which GitHub shows in place of the `README.md` in the root folder. That one stays Mozilla's, word for word.
- **We do not repair Mozilla's code here.** If we find a fault in Mozilla's code, it belongs in Mozilla's project, not in a patch of ours.
- **Our folder has its own dependencies.** Mozilla's package does not install, build, test or publish anything of ours, and ours does not import anything of theirs.
- **Taking an update** is a normal merge from `mozilla/firefox-mcp` into our `main`, through a pull request, with Mozilla's tests and ours. We do not rewrite published history.
- **We do not release Mozilla's package.** This fork publishes nothing under Mozilla's name.
