# Specification

> **Draft for review.** Everything on this page is planned. Nothing of it is built.

This page is exact enough to build version 1 from. What version 1 is for is in [DEFINITION.md](DEFINITION.md), why it has this shape is in [BLUEPRINT.md](BLUEPRINT.md), and who builds what in which order is in [PLAN.md](PLAN.md). "P-" numbers are the experiments in [ASSESSMENT.md](ASSESSMENT.md#4-experiments).

## 1. How to read this page

- **Requirements** stand in tables with an ID, for example R-SITE-03. "Must" and plain statements in these tables are binding. Text outside the tables explains.
- **Tests** stand in the last column. The automatic test of a requirement carries its ID in its name, so that a script can show what is covered.
- **Limits** such as `QUESTION_TIME` are names. Their values are in [section 17](#17-limits).
- **Errors** such as `site_closed` are explained in [section 15](#15-errors).
- **Working names.** Until there is a public name, folder, command and registration are called `own-firefox` (`own_firefox` where Firefox does not allow a hyphen).

| Kind of test | What it is |
| - | - |
| U | A test of one function, without a browser |
| F | A real Firefox with a temporary profile, the add-on and the test site. The test sends calls as our server would, and presses real buttons through WebDriver BiDi |
| P | The real helper, server or set-up command as running programs, without Firefox. The test itself speaks on the other side. What depends on Firefox is never tested in this way only |
| E | The whole chain: a reference MCP client, our server, the helper, Firefox |
| M | By hand, with written steps. The result is recorded with date and versions |

**The test build** is the add-on plus calls and waiting places that only tests need, for example a call that returns what it was given. They are in files of their own, and R-REL-04 proves that the signed package does not have them and is otherwise the same. Before a release, tests that need them run on the test build of the same commit, and all others on the signed package.

What Firefox does is never taken from an imitation. Where a real Firefox cannot produce a fault on demand, the test cuts or kills the real part.

## 2. Modules

Everything lives in `own-firefox/`.

| Module | Is responsible for | Does not | May use |
| - | - | - | - |
| `protocol/` | Message forms, their checks, limits, error codes | Do anything by itself | Nothing |
| `addon/core/connection` | Port to the helper, greeting, versions, reconnecting | Look into calls | `protocol` |
| `addon/core/sessions` | Sessions and their states, stop | Decide about sites | `store`, `questions` |
| `addon/core/tabs` | Which tab belongs to which session, groups | Read pages | `store` |
| `addon/core/sites` | Site rules and Firefox's site permission | Show anything | `store` |
| `addon/core/questions` | The queue of questions and their answers | Decide without the user | `store`, `ui`, `private` |
| `addon/core/bigsteps` | Says whether a described step is a big step. Pure function plus word lists | Touch a page | Nothing |
| `addon/core/private` | Recognises private fields, text and addresses. Pure functions | Store what it finds | Nothing |
| `addon/core/gate` | The only way to a page: runs the checks in order, then the step | Keep rules of its own | All of `addon/core`, `page` |
| `addon/core/capture` | Takes and covers screenshots | Be called except by `gate` | `private` |
| `addon/core/journal` | The list of actions | Hold page content | `store` |
| `addon/core/store` | Saved state and its versions | | `protocol` |
| `addon/page/` | Reads one document or does one step in it | Send messages or keep secrets | `private`, `protocol` |
| `addon/ui/` | Question window, status panel, settings, first page | Decide | `questions`, `sessions`, `sites`, `journal` through messages |
| `local/server` | MCP on one side, our messages on the other | Decide, or store anything on disk | `protocol`, the MCP library |
| `local/helper` | Passes messages between sockets and Firefox | Look into them | `protocol` |
| `local/setup` | Registers, checks and removes | Change settings of the AI client | `protocol` |
| `testsite/`, `tests/`, `compare/` | Test pages, tests, comparison with Claude in Chrome | Ship to users | All |

| ID | Requirement | Test |
| - | - | - |
| R-MOD-01 | Only `gate` may call the Firefox functions that run a script in a page, open, close, load or move a tab, or take a picture. `capture` and `tabs` offer theirs to `gate` only | U: a check of the source finds these functions in no other module |
| R-MOD-02 | The add-on contains no code from outside, loads none, and does not turn text into code. Its pages have a content security policy that allows only its own files, no connections and no embedding | U: a check of the built package. F: a page of the add-on that tries each of these fails |
| R-MOD-03 | None of the three parts can open a network connection or a network port. The add-on has no such function in its files. The helper and the server use only sockets with a path in our folder, through one file that takes nothing else. The parts of the MCP library that speak HTTP are left out when the programs are built | U: a check of the built files finds none of the functions for HTTP, TLS, UDP or WebSockets, and finds the function for sockets in that one file only. It passes on a right build and fails on one that listens on a port number. E: R-REL-02 |
| R-MOD-04 | The page script answers only through its return value. The core accepts messages only from the add-on's own pages, recognised by the sender Firefox reports, never from a page script, a page or another add-on | F: a page, a page script and a second add-on send each message the core knows. Nothing changes |
| R-MOD-05 | If a check in the core ends with an unexpected error, the answer is "no": the step does not run and the client gets `internal_error` | U: each check is made to throw once |
| R-MOD-06 | At each start the core checks that Firefox has every function it needs. If one is missing, the tools that need it answer `unsupported_firefox`, and the panel says so. If the gate itself cannot work without it, the add-on stays off and says why | U, F: functions hidden one by one in the test build |
| R-MOD-07 | The page script is placed only by a step or a reading, only in the one document meant, and only in the add-on's own script world, never in the page's. None is declared in the manifest or registered in advance | U: a check of the package. F: a tab of the user on a site with an "always" rule has no script of ours |

## 3. Connection

### The way between the parts

- Firefox starts the helper through native messaging when the add-on is switched on. The helper belongs to this one Firefox.
- The helper opens a socket in the folder `own-firefox` inside the user's private runtime folder: `$XDG_RUNTIME_DIR`, or `/run/user/<user id>` if that variable is missing. The socket's name is 32 random hexadecimal digits and `.sock`.
- Each AI client session starts its own server. The server looks into that folder and connects to the helper that says it is active.

### How a server finds the active helper, and how two helpers avoid each other

The first message on every connection to a helper is for the helper itself. It is one of the first two in this table. If it is anything else, the helper closes the connection. After a server has got the answer `active`, the helper passes on everything that follows without reading it.

| Type | From | Fields | Meaning |
| - | - | - | - |
| `who` | Server, helper, set-up command | | Are you active? |
| `leave` | Set-up command | | End now. Used by `own-firefox remove` |
| `i_am` | Helper | `state`: `starting` or `active` | The answer to `who` |

| Moment | What a helper does |
| - | - |
| Start | It creates its socket under its new name, state `starting`. Only then does it look for others and asks each of them `who` |
| The other socket refuses the connection | Nobody listens there any more. The file is removed |
| The other one answers `active`, or accepts the connection but does not answer within `FIND_TIME` | It is alive. The new helper asks again, three times in all, one second apart. If it is still there, the new one tells its Firefox `another_firefox` and ends |
| The other one answers `starting` | The one with the lower name goes on. It asks again once a second and follows the row that fits the new answer. The other one tells its Firefox `another_firefox` and ends |
| No other one is left | It looks once more. If nothing new is there, it greets the core. With the core's `welcome` its state becomes `active`, and from then on it takes servers |
| Its input from Firefox ends, or it gets `leave` | It closes and removes its socket first, and then ends |

A server asks all sockets it finds at the same time and takes the one that answers `active` within `FIND_TIME`. It never removes a socket.

### States of the connection

| State | Meaning | Goes to |
| - | - | - |
| `off` | The user has not switched the add-on on, or pressed stop | `connecting`, only when the user switches it on |
| `connecting` | The helper is starting, or versions are being compared | `ready`; `retrying`; `broken` if versions do not fit, another Firefox is connected, or the local programs are missing; `off` |
| `ready` | Servers can connect | `retrying` if the port ends; `off` |
| `retrying` | The port ended. The core tries again after 1, 2, 4, 8 and 16 seconds | `ready`; `broken` after the fifth try; `off` |
| `broken` | The panel names the reason and what to do. The core tries again once a minute, woken by a timer in Firefox, which also starts a stopped background script | `ready`; `connecting` when the user presses "try again"; `off` |

| ID | Requirement | Test |
| - | - | - |
| R-CON-01 | While the state is `off`, no helper runs and no call reaches the core. What a client hears then is in the table of R-SES-10 | E: a server started while off gets `not_connected`; the list of processes shows no helper |
| R-CON-02 | `off` and "on" are stored and survive a restart of Firefox. After installation the state is `off` | F: restart in both states |
| R-CON-03 | The helper refuses to start its socket if the runtime folder is missing, is a link, belongs to someone else or is open to others. It never uses another place. Our folder has mode 0700, the socket 0600 | U: each case. P: modes of folder and socket are read from the disk |
| R-CON-04 | A connection from another user of the computer fails | M: a second account on a test computer tries to connect |
| R-CON-05 | At most one helper per user is active, by the table above | P: 50 rounds with two helpers started together, some with sockets left over from a killed helper. A helper that is paused by the system for 10 seconds in each state and then goes on never leads to two active ones, and none waits longer than 5 seconds after the other one has become active |
| R-CON-06 | A socket left over by a dead helper is removed by the next helper and does not disturb a server | P: kill the helper, start again |
| R-CON-07 | The helper ends within 2 seconds after its input from Firefox ends, and removes its socket. Our server ends within 2 seconds after its input from the client ends | E: close and kill each side |
| R-CON-08 | The core follows the state table above. It never starts a helper faster than the table says | F: a helper that dies at once, five times |
| R-CON-09 | While the state is not `off`, something always starts a stopped background script again: a timer in Firefox at least once a minute, the start of Firefox, and the opening of the panel. The script then reads its state and connects again without the user | F: stop the background script in each state except `off`, and wait |
| R-CON-10 | If the server finds no active helper, a call returns `not_connected` within 2 seconds (after stop see R-SES-10), with a text that names the three usual reasons: Firefox is closed, the add-on is off, set-up is missing. The next call looks again | P: no folder, no socket, a dead socket, a socket that does not answer |
| R-CON-11 | A restart of the add-on never takes its own old helper for another Firefox | F: 50 restarts of the add-on, none of which shows `another_firefox` |

## 4. Messages

### Form

A message is one JSON object in UTF-8, preceded by its length in bytes as a 32-bit number, lowest byte first. This is the form Firefox uses for native messaging on the systems we support. The socket uses the same form.

Between helper and core, each message is wrapped so that several servers can share one port:

| Wrapper | Meaning |
| - | - |
| `{ "link": 3, "open": true }` | Server number 3 has connected |
| `{ "link": 3, "message": { … } }` | A message from or to server number 3, unchanged |
| `{ "link": 3, "closed": true }` | Server number 3 is gone. In the other direction: close it |
| `{ "link": 0, "message": { … } }` | The helper itself, only for its greeting |

### The messages

The messages for the helper itself are in [section 3](#3-connection). All others:

| Type | From | Fields | Meaning |
| - | - | - | - |
| `hello` | Server, helper | `part` (`server` or `helper`), `release`, `protocol` (`lowest` and `highest` version it knows), from the server also `client` (`name`, `version`) and, if it has one, `resume` (a token) | Greeting |
| `welcome` | Core | `protocol` (the version both use), `release`, and to a server `resumed` (yes or no) | Versions fit |
| `refuse` | Core, helper | `code`, `message`, `update` (`add-on` or `local programs`, only for `version_mismatch`) | No connection |
| `session` | Core | `state` (`active` or `ended`), `token` if active, `reason` if ended: `stopped_by_user`, `ended_by_user`, `away_too_long`, `too_old` or `restarting` | The session changed |
| `call` | Server | `id`, `tool`, `args` | One tool call |
| `progress` | Core | `id`, `state` (`waiting_for_user` or `working`) | Sent at once and then every `PROGRESS_EVERY` |
| `result` | Core | `id`, `ok: true`, `info`, and if needed `page` and `image`; or `id`, `ok: false`, `error` | The one answer to a call |
| `cancel` | Server | `id` | The client no longer wants the call |
| `bye` | Server | | The client has closed the session |

### Our words and the page's words

They never share a field.

- **`info`** holds only values the add-on made itself: numbers, yes or no, fixed words, names of tabs, references, and the site of a tab as Firefox reports it.
- **`page`** holds everything a page can choose, such as text, names, titles and addresses, and also the sites of its frames and of the pages it leads to. It is a list of parts. Each part names the one site it comes from, or with `closed_site` the one that was reached and is closed. Content of two sites never stands in one part.
- **`image`** holds `kind` (always `jpeg`) and `data`.

```json
{
  "type": "result", "id": 12, "ok": true,
  "info": { "outcome": "done", "tab": "t2", "site": "https://shop.example", "changes": ["content"] },
  "page": [ { "site": "https://shop.example", "title": "Basket", "address": "https://shop.example/basket" } ]
}
```

An error has these fields. `info` is there only if the table in [section 13](#13-tools) or [section 15](#15-errors) says so, and follows the same rule as above.

```json
{ "type": "result", "id": 13, "ok": false, "error": { "outcome": "refused", "code": "site_closed", "by": "user", "message": "The user has not opened this site.", "info": { "tab": "t2", "site": "https://other.example" } } }
```

`outcome` is one of the [three outcomes](BLUEPRINT.md#the-three-outcomes-of-a-step). `done` comes with `ok: true`. `refused` and `unknown` come with `ok: false` and a code from [section 15](#15-errors). `by` is `user`, `rule`, `core` or `nobody`.

| ID | Requirement | Test |
| - | - | - |
| R-MSG-01 | A message that is not valid JSON, has an unknown type, lacks a field, has an unknown field or a value outside its limits is refused. Nothing is guessed or repaired. From the server: the call gets `bad_request` if it has a usable `id`, otherwise the core closes the link. From the core: the server gives its open calls `outcome_unknown`, closes the connection and connects again as after a break | U: a list of at least 100 broken messages. E: ten of them sent by a false server. P: ten of them sent to a server |
| R-MSG-02 | Size limits hold on every border: `CALL_SIZE` towards the core and `RESULT_SIZE` back. The helper closes a link that announces a larger message, without reading it, before anything reaches Firefox, and the other links go on. It checks size and outer form only | E: one byte below, at and above each limit; a second session keeps working |
| R-MSG-03 | The helper passes messages on unchanged, and never writes a message or part of one to a file or log | P: compare what goes in and comes out for 1,000 random messages; search its output for marked text |
| R-MSG-04 | At the greeting, both sides use the highest protocol version they share. If there is none, the core answers `version_mismatch` and names the part that is older. A message before the greeting closes the link | U: all combinations of ranges. E: an older and a newer server |
| R-MSG-05 | The add-on knows the oldest release of the local programs that is still safe. An older one gets `version_mismatch` with the command that updates it | E: a server that reports an older release |
| R-MSG-06 | A new field or a new meaning needs a new protocol version. The add-on supports the current and the one before it for as long as the earlier one is safe | U: recorded messages of each published version are kept and replayed. This starts with version 2 |
| R-MSG-07 | Each call that reaches the core gets exactly one `result`, also after stop, a refusal, a cancellation or an error in the core, as long as its connection exists | E: the list of all error cases, counting results |
| R-MSG-08 | Call numbers grow within a session, also across a break. A number that is not higher than the last one gets `bad_request` and does not run | E: send the same call twice, also before and after a break |
| R-MSG-09 | `info` and `error` never contain text that a page can choose. The one exception is a site as Firefox reports it: that of a tab of the session, one with a rule of this session, or the one that a refusal is about. | U: the result forms allow only the values of section 13. F: a page with marked text in every place a page can fill |
| R-MSG-10 | The server turns a result into MCP text blocks: first `info` as JSON, then each part of `page` between two lines that carry its site (or its `closed_site`) and a random number made for this result. A part begins with one line for each of `tab`, `frame`, `title`, `address`, `holds`, `left_out`, `more_left_out` and `closed_site` that it has, written as name, colon and value, with the page's words in quotation marks as in [section 13](#13-tools). After an empty line comes its `text`. A picture is a block of its own. An error is one text block with `isError` | U: page text that contains such lines with other numbers stays inside. P: with the reference client |
| R-MSG-11 | If the connection ends, the server answers all open calls with `outcome_unknown` at once. If a call is sent and nothing arrives for `SILENCE_TIME`, it answers with `outcome_unknown` and sends `cancel`. A late result is dropped, never delivered | P: a connection that ends, and a helper that stops passing messages on |
| R-MSG-12 | On `cancel`, a step that was not handed to a page never starts, and its question closes. A step that was handed over is not undone, and if the page was busy, it can begin only within `START_TIME` (R-STEP-10). The result is `cancelled`, by the table of R-SES-13. The server gives the client no answer to a call that the client itself has cancelled, as MCP asks | F: cancel in each phase |
| R-MSG-13 | No part ever sends a call a second time by itself | E: cut the connection in each phase, count the steps on the test site |
| R-MSG-14 | The helper answers `who` and `leave` itself and reads nothing after them. A first message of any other type closes the connection | P: each type as first message |

## 5. Sessions and stop

A **connection** is one server that is connected. A **session** is the user's yes to that connection. A connection has at most one session at a time, and a session outlives its connection for `AWAY_TIME`.

| State | Meaning |
| - | - |
| `new` | Connected, no session |
| `asking` | The question for a session is shown, or waits in the line |
| `active` | Session with a connection. Calls are carried out |
| `away` | Session without a connection. Nothing new starts |

**The pause.** After certain events no connection gets a question for a new session for `SESSION_PAUSE`. It holds for all connections without a session, because the core cannot tell programs apart. Active sessions go on. The user can lift it in the panel. It starts:

- at once after a no, and when the user ends a session in the panel;
- after the second question for a session in a row that nobody answered in time;
- after the third in a row that ended without a yes in any way, for example because its call was cancelled or its connection ended.

The questions of all connections are counted together. A yes starts the counts anew, and so does the start of a pause. When the pause starts, all other questions for a session close, whether shown or waiting, and their calls get `session_refused`. These questions do not count.

What each event does. A field with "-" cannot occur.

| Event | `new` | `asking` | `active` | `away` |
| - | - | - | - | - |
| A call other than `status` | If `session_ended` still has to be said (R-SES-12): that, stays `new`. Else, in the pause: `session_refused`, stays `new`. Else, if there is no place for one more session (R-SES-04) or question (R-ASK-04): `busy`, stays `new`. Else a question, `asking` | Waits for the same question | Runs | - |
| Yes | - | `active`. The waiting calls go on in their order | - | - |
| No, or the window is closed | - | `new`, and the pause starts. Waiting calls get `session_refused` | - | - |
| No answer within `QUESTION_TIME` | - | `new`. Waiting calls get `question_timeout`. The second in a row starts the pause, and so does the third in a row without a yes | - | - |
| The last waiting call is cancelled | - | `new`, the question closes. The third in a row without a yes starts the pause | Stays `active` | - |
| `bye` | The connection is gone | The question closes, the connection is gone. The third in a row without a yes starts the pause | The session ends, the connection is gone | - |
| The connection ends without `bye` | The connection is gone | The question closes, the connection is gone. The third in a row without a yes starts the pause | `away` | - |
| A server greets with the right token | - | - | The old link is closed as if its connection had ended, then the new one takes the session up. Two links never hold one session | `active` |
| `AWAY_TIME` is over | - | - | - | The session ends |
| `SESSION_IDLE` has passed without a call, or `SESSION_LIFE` since the yes (R-SES-14) | - | - | The session ends, `new` | The session ends |
| The user ends the session in the panel | - | - | The session ends, `new`, and the pause starts | The session ends, and the pause starts |
| The background script is stopped by Firefox. This also ends all connections | The connection is gone | The question closes, the connection is gone. The third in a row without a yes starts the pause | `away` | Stays `away`. The time goes on |
| Stop | The add-on is `off`. All connections are gone | The same, the question closes | The same, the session ends | The same, the session ends |
| The pause starts because of another connection | Stays `new` | `new`, the question closes. Waiting calls get `session_refused` | Stays `active` | Stays `away` |
| The pause is over or lifted | The next call asks | - | - | - |

**When a call is cut short.** "Not started" means: it waits in the line, or for a question before its step. "In the page" means: the step was handed to the page. A question about a site that only the step has reached (the last question in [section 11](#11-how-a-step-runs)) comes after the step, so such a call is never refused. If it is cancelled or its tab goes, it ends as without a yes: `done` with `closed_site`. After a stop or the end of the session it ends as "In the page", also when the time of the session is over.

| What happens | Not started | In the page | Who answers |
| - | - | - | - |
| `cancel` | refused, `cancelled` | unknown, `cancelled` | The core, at once |
| The user ends the session | refused, `session_ended` | unknown, `session_ended` | The core, at once |
| The time of the session is over (R-SES-14) | refused, `session_ended` | Cannot happen while the step runs: the session ends after it | The core, at once |
| Stop | refused, `stopped_by_user` | unknown, `stopped_by_user` | The core, before it ends the port |
| The tab is closed | refused, `tab_closed` | unknown, `tab_closed` | The core, at once |
| The tab leaves the session in any other way (R-TAB-07) | refused, `tab_not_yours` | unknown, `tab_not_yours` | The core, at once |
| `bye` | Nobody is there to be told. The list of actions keeps: refused, `session_ended` | The list keeps: unknown, `session_ended` | - |
| The connection ends, for whatever reason | unknown, `outcome_unknown`. The step never starts, but the server cannot know that | unknown, `outcome_unknown` | The server, at once |

| ID | Requirement | Test |
| - | - | - |
| R-SES-01 | A session becomes active only through the user's yes in our window, before its first call, also if all its sites have an "always" rule. No setting of the client, file of a project or option of a program can replace it. The question shows the name the client gives itself as "calls itself", cut to 40 characters | F: every other way into `active` is tried |
| R-SES-02 | `status` works in every state, asks nothing, and tells only what section 13 lists. It does not reveal "always" and "never" rules or other sessions | E: with rules and a second session present |
| R-SES-03 | The core follows the event table above, in every field | F, E: one test for each field that can occur; a program that connects 100 times during the pause; one that asks and cancels again and again, and one that asks and says `bye`; three programs that ask at once, and the user says no to the first |
| R-SES-04 | At most `SESSIONS_MAX` sessions are active or away. One more gets `busy` | E |
| R-SES-05 | Tabs, references, questions, session rules and results belong to one session. A tab of another session gets `tab_not_yours`, the same answer as one that does not exist. A reference of another session gets `page_changed`, the same answer as one that was never given | E: two clients use each other's values in every tool |
| R-SES-06 | Only a server that greets with the token of a session within `AWAY_TIME` takes that session up without a question. Any other server is `new`, also one with a wrong or old token. The token is random, at least 128 bits, made when the user accepts, void when the session ends, and never written to disk by any part | E: helper killed; server cut for less and for more than the time; a server that is back before the core has noticed the end; another server without token, and one with a wrong or old token, during `away` |
| R-SES-07 | When a session ends for any reason, its running call ends, its questions close, its session rules and tab list are deleted, its group is dissolved, and its tabs stay open | E: `bye`, killed client, time-out, stop |
| R-SES-08 | A stop of the background script by Firefox loses nothing but the pieces that [section 16](#16-settings-saved-state-set-up-and-removal) marks as lost. A session is gone when Firefox closes or the add-on restarts | F: stop the background script in each state; restart Firefox. Stop it between `read_page` and `click`, leave the page, read again and use the old reference: `page_changed`. The same for tab names, call numbers, refusals and the mark "handed over" |
| R-SES-09 | **Stop**, in the panel, in every question window and as a keyboard shortcut the user can set. In this order: the core stores `off`, and from that moment it hands no step to a page; all questions close; each running and waiting call gets its result and each server a `session` message; the core ends the port, at the latest `LAST_WORDS` after the press. A step that was handed over just before can still begin if its page was busy, but only within `START_TIME` (R-STEP-10). So the panel shows "stopping" for as long as a step can still begin, at the latest until `START_TIME` after the press, and then "stopped". If there is no such step, it shows "stopped" at once. Stop never waits for a page or a program | F: press stop during each kind of step and question; restart right after. A page that is busy for 3 seconds gets a click and half a second later stop: it sees no event, and "stopped" appears within 1 second after the press |
| R-SES-10 | What a client hears after stop: a server that was connected gives `stopped_by_user` for its running calls within 1 second, and for each later call by itself, until it finds an active helper again. A server that was started after the stop gives `not_connected`. When the user has switched the add-on on again, the next call of either asks for a new session. For this, a server forgets its token as soon as a `session` message says `ended` with the reason `stopped_by_user`. With any other reason it keeps the token until the client has heard `session_ended` (R-SES-12) | E: each of the three cases; the time is measured in 100 runs |
| R-SES-11 | A step with several parts, such as typing several lines, a double click or waiting, checks for stop, cancel, the end of the session and the end of the connection before each part | F: stop during a long text; the rest is not typed |
| R-SES-12 | After a session has ended other than by stop, the client hears `session_ended` exactly once: for its running calls or, if there was none, for its first call afterwards. This also holds if a server comes back too late or after the add-on was restarted: the core answers its old token with `resumed: no` and remembers to say it. The message says that the old tabs are no longer available, and whether the next call asks for a new session or the pause holds | E: ended by the user, by `AWAY_TIME`, by its age, and by a restart of the add-on, each while no call runs, and again with the connection cut before the next call: the first call gets `session_ended`, the second a question, or `session_refused` in the pause. Running calls: R-SES-13 |
| R-SES-13 | A call that is cut short ends as in the table above. A result that is ready while the session is `away` is dropped and noted in the list of actions | E: each row in each of the two moments, and while the question about a site that only the step has reached is open. There no row gives `refused` |
| R-SES-14 | No yes lasts for ever. A session ends after `SESSION_IDLE` without a call, and at the latest `SESSION_LIFE` after the user's yes, with the reason `too_old`. A call that waits, also for a question before its step, counts for the first time but not as started. The core looks at both times before it starts a call and once a minute. When one is over, no further step starts. If no step is in a page, the session ends at once, and open questions close. Otherwise it ends as soon as the last such step has ended. The pause does not start | F, with shorter times in the test build: between two calls, during a step, while calls wait in the line, while a question is open (a yes afterwards does nothing), while the question about a site that only the step has reached is open, with steps in two tabs, while `away`, and after a stop of the background script |

## 6. Tabs

| ID | Requirement | Test |
| - | - | - |
| R-TAB-01 | A session can use only tabs it opened, tabs opened by those tabs, and tabs the user handed over. All other tabs are invisible to it, also their number | E: with 10 foreign tabs, in every tool and result |
| R-TAB-02 | The session's tabs are in one tab group. Its name starts with "AI:" and the client's name, cut to 20 characters. The group appears with the first tab | F |
| R-TAB-03 | Tabs are named `t1`, `t2` and so on for each session, and a name is never used again | U, E |
| R-TAB-04 | A tab opened by a tab of the session joins the session, whatever opened it. It has no rights of its own: its site needs a rule. If neither the client nor the core opened it, it counts as handed over | F: link, `window.open` after a real click, `target="_blank"` |
| R-TAB-05 | A tab moved into the group is not part of the session, and the client cannot see it. The question window asks the user whether to hand it over, with its title and site. Without a yes it is taken out of the group again, also if the line of questions is full, or if the background script was stopped while the question waited. A tab that was refused twice is taken out without a question, and after five refused tabs in a row every tab is, until the user lifts this in the panel | F: by hand, and by a second add-on; with a full line; with the background script stopped; the same tab three times, and six new tabs one after the other |
| R-TAB-06 | "Share this tab" in the panel hands over the tab in front to the session the user picks, without a further question | F |
| R-TAB-07 | A tab leaves the session at once when it leaves the group, when the group is dissolved, when the user takes it back in the panel, and when it is closed. Later calls get `tab_not_yours`. A tab that Firefox does not let into the group does not join | F: each case, also in the middle of a step, which then ends by R-SES-13 |
| R-TAB-08 | At most `TABS_MAX` tabs per session. `tab_open` then gives `limit_reached`. A tab opened by a page beyond that stays outside the session | F |
| R-TAB-09 | New tabs open in the background unless the call says `show`, and in Firefox's default container. For links in a tab of another container see [section 12](#12-addresses-frames-new-tabs-and-other-turns) | F |
| R-TAB-10 | After a crash, Firefox may restore a group without a session. It gives nobody access to its tabs. The add-on does not touch such a group, because it cannot tell it from one the user has made | F: kill and restore |

## 7. Site rules

A **site** is scheme, host and port, for example `https://shop.example`. `https://www.shop.example` is another site. Firefox can also keep sign-ins apart in containers. The same address in another container therefore counts as another site, for every rule and question except "never". A question about it says "in another container".

| Rule | Opens the site for | Ends |
| - | - | - |
| Once | The one call that asked | With that call |
| This session | This session | With the session |
| Always | All sessions | When the user removes it |
| Never | Nobody, and nobody asks. It covers the host with all its subdomains, schemes and ports, in every container | When the user removes it |

To each "always" rule the user can add "ask before every change here". It makes that site stricter than the level in [section 9](#9-big-steps), never looser. We keep no list of sites on which "always" is not offered, and the guide says so.

Which site a document belongs to:

| Document | Site |
| - | - |
| `http:` and `https:` | Its own scheme, host and port |
| `about:blank` and `srcdoc` frames | The site of the page that contains or opened them |
| `blob:` | The site inside the address |
| `data:` frames | None. Always closed |
| Everything else: `about:`, `file:`, `moz-extension:`, `view-source:`, Firefox's PDF viewer, pages where Firefox forbids add-ons | None. `unsupported_page` |

| ID | Requirement | Test |
| - | - | - |
| R-SITE-01 | Without a rule, a site is closed: nothing in it is read, changed or photographed, and its title and full address are not given to the client. Leaving, closing and showing a tab stay possible (R-STEP-09) | F: all tools on a site without a rule |
| R-SITE-02 | Rules that open a site match exactly, without any placeholder. Another scheme, port, host or subdomain is another site. Hosts are compared in their ASCII form | U: a table of at least 60 pairs, with punycode, trailing dots, upper case, IPv6 and default ports. F: one site in two containers |
| R-SITE-03 | "Never" wins over every other rule. For `localhost` and addresses made of numbers it covers only the exact port, so that one local project does not close another. "Once" and "this session" never reach another session | U, E |
| R-SITE-04 | Both locks are needed: our rule, and Firefox's permission for the host. If one is missing the site is closed | F: rule without permission; permission without rule |
| R-SITE-05 | A yes in our question window asks for Firefox's permission in the same click, if it is missing. If the user refuses that, no rule is stored, and the client gets `site_closed` | F: Firefox's question answered with yes and no. If a test cannot press "no" there, M |
| R-SITE-06 | Firefox's permission for a host is given back when no rule needs it any more: after the step for "once", at the end of the session for "this session", when the user removes an "always" rule, and at once for "never". When the background script starts, it gives back what no rule needs. The permission for all sites is not touched here (R-SHOT-02) | F: read Firefox's list after each case, also with two ports of one host |
| R-SITE-07 | If the user takes Firefox's permission away in Firefox's own settings, the site is closed at once, whatever our rules say. The next step on it asks again | F |
| R-SITE-08 | The core checks the site of every frame itself, also when Firefox would refuse. A step in a frame needs the frame's site and the sites of all pages around it to be open | F: open frame in a closed page, and the reverse |
| R-SITE-09 | **No question without end.** After two refusals in a row of the same question in a session, further calls that would need it get the same answer as the second one, without a question. If the second one was cancelled, they get `refused_by_user`. The same question means: for `site` and `carry` the same site; for `address` the same address; for `step` the same tool, site and name of the control or address. After five refusals in a row, of whichever of these four kinds, the session gets none of them any more, and every call that would need one gets `refused_by_user`. An unanswered question counts as refused, and so does one that was shown and whose call the client then cancelled. A yes starts the count of five anew, and the count of two for its own question. The panel shows what is no longer asked, and the user can lift it there. If only the step has reached the site in question, nothing is refused afterwards: the result is `done` with `closed_site`. **The other two kinds** do not count here: for `session` there is the pause of section 5, for `tab` R-TAB-05 | F: each of the four kinds refused twice and asked a third time; refused, allowed, refused: the next one still asks; two different steps refused, and a third one still asks; 1,000 subdomains of one site; the user lifts each of the two limits; unanswered questions; a question whose call is cancelled again and again; a redirect to a site that was refused twice |
| R-SITE-10 | The user can see, change and remove every rule in the settings, also "ask before every change here". A change works for the next step | F |
| R-SITE-11 | Nothing but the user's click in the question window or the settings can create or widen a rule | F: S-1 list, see R-REL-01 |
| R-SITE-12 | **Handing something to a site.** The core asks a `carry` question whenever the client wants to do something on a site that the site can notice and no yes for this site holds in this session. So it always asks before the first such step on a site, whatever was read before. Such steps are `click`, `hover`, `type_text`, `press_key`, `set_field`, `scroll`, and opening any address there except the start page. The start page is the path `/` without query, fragment and user name. Reading does not ask. **The receivers** are the site of the document that gets the step, for a frame the frame's own site; the known target of a link that is used or a form that is sent; and the site of an address that is opened. The question names the receiver and the sites read so far. It says that the client can also bring something from the user's files and from the conversation, and that the site can receive text as soon as it is entered, not only when a form is sent. **Read** means: something of the site stood in `page` or `image` of a result, also from a frame, also a title in `tabs_list`; or `find` or `wait_for` gave an answer about it. **A yes** holds until the session ends, for this receiver and for what comes from the sites that the question named. The receiver itself counts as named. If the session has read another site since, the next step that carries the client's own text to this receiver asks again and names that site too. Such steps are `type_text`; `press_key` with a character; `set_field` with a value that the client writes itself, not one that it chooses, as with an option, a check box or a radio button (numbers, dates, colours and ranges count as written); and an address that no page of this session offered. Clicks and offered links do not ask again. A yes to the `site` question for the same site counts as this yes, for the sites it named, while the rule it gave holds in this session. For this the `site` question says the same things. An "always" rule from an earlier session does not replace the question | F: two sites with "always", nothing read before: text, single key, field, click, option, hover, scroll, address, link and form that lead there, a frame. Each asks as the first step and names the sites read. Reading and the start page do not ask. On an element below the visible part, a page that records everything it can notice has recorded no event, no scrolling and no change of focus before the yes, except that its window has lost the focus. A page with 1,000 links: the first click asks. `wait_for` as the only reading. One receiver twice. A yes for A, then B is read: on A a text, a character, a field and an address that no page offered ask again and name B, each as the first step after it. A click, an option and an offered link do not, and neither does a second text. The same after a yes to the `site` question for A |

R-SITE-12 stops nothing by itself. It makes visible that the client can now hand something over, and from which sites. It cannot judge what is handed over: a model can put the same fact in other words, and text from the user's own files looks like any other text. So the limits are these, and they stand in the guide:

- After a yes, nothing more is asked about the sites it named, unless another rule asks, for example for something that looks like a key (B-02).
- The add-on cannot see that the client has read a file. So a yes also covers what the client reads from the user's files later, and the question says that it can.
- After a yes, clicks and offered links do not ask again, also if another site was read since. By choosing one of many links the client can still carry a little.
- Inside one site there is no question for clicks, so the client can bring something from a private area of a site into a public field of the same site. Whoever runs the site has both already. Others see it when it is sent, and that is where section 9 asks. In a document that several people have open, others see a text while it is typed. Nothing asks then, except at the level "every change".
- Opening the start page, going back or forward, loading again, and showing or closing a tab do not ask this question, although a site can notice them.
- A redirect takes along what the address held, also to a closed site.
- The list of sites read starts empty with each session, although the model may still know what it read in an earlier one.

## 8. Questions to the user

| Kind | Asked when | Answers | A yes holds |
| - | - | - | - |
| `session` | A new client wants to work | Accept, refuse | Until the session ends |
| `site` | A step needs a site without a rule | Once, this session, always, refuse, never | As the rule in section 7 says. "Once" holds until the end of the call that asked |
| `address` | An address that is long, or that no page offered and that could carry something (R-NAV-08) | Allow this address, refuse | For this address, until the end of the call that asked |
| `carry` | The client is about to hand something to a site for the first time, or, after it has read another site, to enter text of its own there or open an address there that no page offered (R-SITE-12) | Allow for this session, refuse | For this site and the sites that the question named, until the session ends |
| `step` | A big step, or any change at the level "every change" | Allow this step, refuse | For one step, until `ANSWER_AGE` after the click (R-ASK-08) |
| `tab` | A tab was moved into the group | Hand it over, refuse | Until the tab leaves the session |

**Several questions in one call** come one after the other in the order of this table. The `step` question is always the last one before the step, so no other question can use up its short time. A question about a site that was reached only by the step comes after it.

| State | Goes to |
| - | - |
| `waiting` | `shown` when it is first in line; `yes` or `no` if a rule that was made meanwhile answers it; `void` |
| `shown` | `yes`; `firefox`, if the yes needs Firefox's own permission; `no`; `expired` after `QUESTION_TIME`; `void` |
| `firefox` | Firefox shows its own question, and our window says so. `yes` or `no` by the user's answer there; `expired` after `FIREFOX_TIME`; `void` |
| `yes` | Holds as the table above says |
| `no`, `expired`, `void` | Final |

A question becomes `void` when its session ends, its connection ends (except a `tab` question, which belongs to no call), its call is cancelled, its tab closes, its page is left, also if "back" brings the same page again, the background script stops, or, for a `session` question, the pause starts. If the user answers Firefox's question with yes after ours has expired or become void, the core gives the permission back at once, because no rule needs it.

Before a waiting question is shown, the core looks whether it is still needed. A rule that the user has made meanwhile answers it.

| ID | Requirement | Test |
| - | - | - |
| R-ASK-01 | Questions appear in a separate window that belongs to the add-on, never inside a page. No page can open, embed, read or script it | F: S-1 list |
| R-ASK-02 | Only real input counts as an answer. An artificial click, a message or a changed address of the window does nothing | F |
| R-ASK-03 | Each question has its own delay. Its answer buttons and keys work only after **this question** has been shown in front for `BUTTON_DELAY` without a break. When it is answered or goes away, its buttons go at once, and the next question starts its own delay. No button is preselected, and the Enter key does nothing until the user has moved to a button | F: click and press Enter before and after. A double click on the first of two questions, and a click at the moment the first one goes away because its call is cancelled: the second stays unanswered |
| R-ASK-04 | One question is shown at a time. Up to `QUESTIONS_MAX` more wait. One more gets `busy`. Questions for new sessions take at most two of the waiting places, so that other programs cannot fill the line for a session the user has accepted | F: also with four programs that ask for a session |
| R-ASK-05 | The window shows who asks, the site (a host with other letters also in its ASCII form), what will happen, and how long the answer holds. **For a session** also how many sites have an "always" rule and which, because the yes opens them to this client. **For an address** the whole address. **For `carry`** what R-SITE-12 says. **For a step** also: the title and address of the page; the address that will be opened, if it is known, and the names of the links in which a page offered it; the element, and if others on the page have the same name which one it is, for example "3rd of 10"; for a double or right click, that it is one; the text that will be entered; the visible text of the closest row, list item, card, dialog, form or section around the element, up to `AROUND_TEXT`; and, if the element belongs to a form or the step sends one, the form's target site, the name and present value of each visible field, private ones only as "private, filled" or "private, empty", and the number of hidden fields | F: compare with the call for each kind; ten equal buttons in a list; a form with 20 fields |
| R-ASK-06 | Text from a page or from the client is shown as plain text, marked as "from the page" or "from the AI client", with invisible and direction-changing characters made visible. What comes from a page is cleaned by [section 10](#10-private-fields). What the client wants to enter or open is not, because it is what the user decides about. A name is cut to `SHOWN_TEXT`, and the user can open the rest. Addresses, values of fields and the text to be entered are never cut: a long one stands in a box that scrolls, with its number of characters | U: a list of hostile strings. F: a text of 20,000 characters; a card number to be entered and an address with a key stand there in full |
| R-ASK-07 | A value for a private field never appears, because such a call is refused before (R-PRIV-06) | F |
| R-ASK-08 | A yes to a `step` question counts for exactly one step: same session, call, tab, document, address, frame, element with the same role, name, type and form target, the same text around it as R-ASK-05 has shown, and the same values to enter. If the step uses a control in a form or sends one, all fields of that form, hidden ones too, must also be as they were when the question was put together. The page script keeps and compares them; the core learns only whether they are equal (R-PRIV-04). It works once and only until `ANSWER_AGE` after the click. Otherwise the client gets `page_changed`. Where something in the form or the text around the element changes by itself, such as a clock, a `step` question therefore ends in `page_changed`; the guide says so | F: change each of these between question and step, among them a hidden field, a private field, a new field, a price beside the button, and the address in a page that never loads again |
| R-ASK-09 | No answer within the time gives `question_timeout`. Closing the window counts as "refuse" | F |
| R-ASK-10 | While a question waits, the toolbar button shows it, and a system notification says that a question is waiting, without naming site or content. A click on it brings the question to the front, as far as the desktop allows | F, M |
| R-ASK-11 | Everything in our windows can be used with the keyboard alone and is named for screen readers. Text has a contrast of at least 4.5 to 1 | F: automatic check. M: one screen reader |
| R-ASK-12 | Our windows never ask for a password or any other secret | M: at each release |
| R-ASK-13 | One call can need several questions and still succeed, however long the user takes for each within its time | F: in a handed-over tab with entered text, go to a site opened before by a long address after reading another one, and answer each question after 60 seconds. The same with a new site. The outcome is `done` |
| R-ASK-14 | While Firefox's own question is open, the call waits in the state `firefox`. No answer within `FIREFOX_TIME` gives `question_timeout` and stores no rule. A later yes in Firefox changes nothing | F: Firefox's question left open, answered in time, and answered too late |

## 9. Big steps

The user chooses one of two levels in the settings:

| Level | A `step` question is asked before |
| - | - |
| **Big steps** (at first) | Every step that a rule below marks |
| **Every change** | Every `click`, `type_text`, `press_key`, `set_field` and `tab_open`, every `navigate` with an address, and everything a rule below marks |

The user can also choose "every change" for a single site (section 7). It means changes, not every call: reading, hovering, scrolling, showing a tab, closing one of the client's own tabs, going back or forward and loading again do not ask at this level either, unless a rule below marks them. The settings say so next to the choice.

### What the rules look at

The page script describes the step, for an address the core does. The function below sees nothing but this description.

| Part | Values |
| - | - |
| `tool` | Name of the tool |
| `key` | For `press_key`: the key with its modifiers, for example `Enter` or `Ctrl+S`. Otherwise empty |
| `control` | `button`, `link`, `check box`, `radio button`, `option`, `slider`, `text field`, `text area`, `editable area`, `other`, or `none`. `button` is also an element with the role `button`, and a link without an address, with a `javascript:` address or with one that leads only to a place in the same page, such as `#` or `#pay`. `other` is any other element that is clicked, for example a box in which a script reacts. A label counts as the control it belongs to, and an element **inside** a control as that control: the nearest one around it that a click on it would use. Name, value, address, form and everything else in this table are then those of the control. If this control stands inside a link, a click opens the link as well. Then both are judged, and one "ask" is enough |
| `name`, `tooltip` | What a screen reader would call the control, and its tooltip. For an option, the text of the option. Empty if there is none |
| `value` | Only for buttons: the value the button carries |
| `address` | For `tab_open`, `navigate` with an address or `reload`, and a link with a known target: the parts of path, query and fragment between the signs `/ ? & = ; #`, decoded. Otherwise empty |
| `offered_names` | For `tab_open` and `navigate` with an address or `reload`: the names of all links in which pages of this session offered this address. `unknown` if the background script was stopped during this session and no page has offered the address since. Otherwise empty |
| `download` | Whether the link, or one that offered the address, is marked as a download. Also for `reload` |
| `form` | `none`, or: does it hold a private field ([section 10](#10-private-fields)); does it have a search role or type; does it have exactly one text field; does this step send it; is its target another site than the page's (`yes`, `no`, or `unknown` if nobody can see the target); and `buttons`, those that can send it, each with name, tooltip and value. In an HTML form that is the one button that Enter would press, in a group without an HTML form every button of the group. The list can be empty |
| `dialog` | `none`, or the dialog in which the control stands: `with_fields` if it holds a field to fill in, otherwise `without_fields`. Check boxes and radio buttons do not count as fields here, because "Do not ask again" stands in many warnings |
| `closed_frame` | Whether the tab holds a frame whose site is closed to the client, or another document with a private field. The fields for a card often stand in a frame of their own |
| `language` | The language of the page, or `unknown`. Firefox's `i18n.detectLanguage()` looks at nothing but the text it is given, here the first `LANGUAGE_TEXT` of the visible text. It names the languages it finds with their shares and says whether the result is reliable (P-28). **Not reliable**, mostly because there is hardly any text: if it names at most one language, the page's `lang` mark counts. If it names several, or if there is no mark or an empty one, the language is `unknown`. **Reliable:** the first language counts if its share is at least `LANGUAGE_SHARE` and the mark is missing or names the same language. Otherwise the language is `unknown`. Only the first part of a mark is compared, so `en-GB` is `en`, and `no` is the same as `nb` or `nn` |
| `handed_over` | Whether the user handed over the tab |
| `leaves_page` | `yes` for `navigate`, `tab_close`, a link with a known target outside this page, and a step that sends a form. `unknown` for any other button or link, because a script may lead away. `no` otherwise |
| `text_entered` | `yes`, `no`, or `unknown` (R-NAV-10) |
| `loses_text` | `yes` if the step would replace or delete text in a field that the client has not entered, `no`, or `unknown` |
| `secret` | Whether the text to enter, or what the field would then hold, contains a card number (PF-04) or something that [looks like a key](#10-private-fields). So a number that is entered in two parts is found too |

A published case is such a description with the expected answer. It can also have `tags`, words by which the script counts:

```json
{
  "tool": "click", "key": "", "control": "button", "name": "Delete", "tooltip": "", "value": "",
  "address": [], "offered_names": [], "download": false, "dialog": "none", "closed_frame": false, "language": "en",
  "form": { "private_field": false, "search": false, "one_text_field": true, "sent": false, "other_site": "no",
    "buttons": [ { "name": "Save", "tooltip": "", "value": "" } ] },
  "handed_over": false, "leaves_page": "unknown", "text_entered": "no", "loses_text": "no", "secret": false,
  "rule": "B-03", "result": "ask"
}
```

**Form** means the HTML form a control belongs to. If there is none, it is the closest element around the control that contains input fields and is a dialog, a `fieldset`, or has the role `form`, `group` or `region`. A one-line text field with none of these around it is a form by itself, without a button. A **dialog** is a `dialog` element or one with the role `dialog` or `alertdialog`.

**To use a control** means: to click it, to press Enter or Space on it, to set a check box or radio button, to choose an option, or to move a slider. Clicking into a text field, typing, hovering, scrolling and reading do not use a control. Enter in a one-line field does not use it either, and neither does Enter on a check box or radio button of a form: it sends the form.

**To send a form** means: to use a button that sends it, or to press Enter as just described. In the second case the button in `buttons` is judged as if it were used. If there are several, each one is judged, and one "ask" is enough. Where there is no HTML form, nobody can see which button sends the fields, so every button in the group counts as one that does.

**Where a form goes** can be seen only if it is an HTML form with an address as its target, or without any, which means the page's own address. For a group without an HTML form and for a target that begins with `javascript:` it is `unknown`. B-10 and B-11 treat that like the page's own site, because a script of the page can send the fields anywhere, whatever the form says.

### The rules

They are checked from top to bottom, and the first one that fits decides. Everything unknown comes before the first rule that says "no question", with two exceptions. An unknown target of a form does not ask by itself, as said above. And `leaves_page: unknown` does not ask, because otherwise every button in a tab with a draft would. That such a button can leave the page and lose the draft is a known miss and stands in the guide.

| Rule | The step | Asks |
| - | - | - |
| B-01 | Uses a control in a form that holds a private field, or sends such a form. This includes signing in and paying | Yes |
| B-02 | Enters text with a card number or with something that looks like a key | Yes |
| B-03 | Uses a control whose name, value or tooltip holds a word from the **ask list**, for example buy, order, pay, book, send, submit, post, publish, share, reply, delete, remove, cancel, transfer, confirm, approve, accept, agree, allow, grant, invite, sign, subscribe, save, apply, merge, enable, disable, block, install, upload, archive, move. Words that only look like it, such as "order history", "recent order" or "sort order", are on the **exception list**. An exception takes only its own words out of the name, and the rest is still compared with the ask list. The same for an address that is opened or loaded again, or that a link leads to: if a link that offered it has such a name, if `offered_names` is `unknown`, or if one part of the address has at most three words and one of them is on the **address list**, for example delete, remove, unsubscribe, confirm, approve, cancel, logout. So `/post/5/delete` asks and `/blog/how-to-delete-old-files` does not | Yes |
| B-04 | Uses a link marked as a download, or opens the address of one | Yes |
| B-05 | Uses a control that has no name | Yes |
| B-06 | Uses a control or sends a form on a page whose language is `unknown` or has no word lists | Yes |
| B-07 | Closes a tab the user handed over. Or leaves its page (`leaves_page` is `yes`), if text was entered there or that is `unknown`. Or replaces or deletes text there that the client has not entered (`loses_text` is `yes` or `unknown`) | Yes |
| B-08 | Presses a key with Ctrl, Alt or Meta. Or a letter, digit, sign, Delete or Backspace while no text field, text area or editable area has the focus. Or Enter or Space while neither such a field nor another control has it. Many sites use them as shortcuts, for example Delete for the marked mail | Yes |
| B-09 | Presses Enter in a text area or an editable area. Many chats send with it | Yes |
| B-10 | Sends a search, but not to another site: a form with a search role or type, or a form with exactly one text field, if the button that is used, or judged in its place, has a word from the **search list**. A form with one field and another button, or without one, is not a search | No |
| B-11 | Sends a form, but not to another site, or uses a `button` or `other` in a form or dialog that sends nothing. And the **whole name** of this control, without signs that are neither letters nor digits, stands on the **step list**, for example next, back, continue, filter, show more, close. In a dialog `without_fields`, only the entries that close it or go back count. In a form on a page with a `closed_frame`, none counts | No |
| B-12 | Sends any other form, or uses any other `button` or `other` in a form or dialog. The button under "Are you sure?" often says only "Yes" or "OK". Or uses a check box, radio button, option or slider in a form or group without a button that sends it, because such a control often works at once | Yes |
| B-13 | Anything else | No |

**Word lists.** One data file per language with five lists: ask, exception, address, step and search. The address list is short, because words like post, order and book are ordinary names in addresses. On the step list, the entries that close something or go back are marked. The lists of all languages are always used together. The page's language only decides B-06. Parts of addresses are split into words like [names in code](#10-private-fields).

**Known misses.** A button outside forms and dialogs whose name is on no list runs without a question (B-13), and so does an address that acts without a word of the address list. "Back" and "forward" can repeat such an address, and nobody can see it before. An address can also start a download without being marked as one. A page with little text can name a wrong language in its `lang` mark, and then B-06 does not help. The same is true if a small part of a page is in another language, or if that part comes after `LANGUAGE_TEXT`. "Next" or "Continue" in a form with several steps does not ask (B-11), although a site can keep or pass on at that moment what was entered, or take an order that is paid with a card it already knows. It can keep or pass on text at every key press too, so a question only here would promise more than it holds. The `carry` question is meant for this, and it says so (R-SITE-12). We do not ask for every unknown button everywhere, because names of people, menus and colours would then ask all day, and people who are asked all day stop reading. In forms and dialogs we do ask, except for links with an address of their own, for names on the step list, and for check boxes, options and sliders in a form that has a button to send it. The price is some needless questions, for example for a day in a calendar or for a filter that works at once. For sites where that is not enough there is "ask before every change". How large the gap is, R-BIG-02 measures.

Cases that show the order: the search form of a page in a language without lists asks (B-06). A button without a name in a form with steps asks (B-05). "Continue" in a handed-over page with entered text asks (B-07). Typing into a field called "Reply" does not ask (B-13). Hovering over "Buy" does not ask (B-13). "Archive" in the tool bar of a mailbox asks (B-03), and the link "Recent order" does not (B-13). Enter in a chat line asks (B-12), whether its form has the button "Go" or none, and also if the line stands in no form at all. A click on "Go" beside a line in no form does not ask (B-13). "Go" in an HTML form asks even if it does not send the form (B-12). "Next" asks if the form goes to another site (B-12). So does "Continue" in a form beside a frame for the card (B-12), and in the dialog "Permanently delete 214 messages?", also with a check box "Do not ask again" (B-12), where "Close" does not (B-11). "Close account" in a dialog asks (B-12), and so does "Buy now, see order history" (B-03). The check box "Public profile" in a group without a button asks (B-12). One field with the button "Search" does not (B-10), unless the form sends to another site (B-12). If "Go" stands beside "Search" in this form, a click on "Go" asks (B-12). "OK" in a dialog asks (B-12), and so do a link "Yes" with the address `#` in a dialog and a clickable box "Place it" in a form. A link "Terms" with an address of its own in the same form does not (B-13). `navigate` to `/post/5/delete` asks, whether or not a page offered it, and so does loading it again (B-03). `/x?id=5`, which a link "Delete" has offered, asks when it is opened and again when it is loaded again (B-03).

| ID | Requirement | Test |
| - | - | - |
| R-BIG-01 | The function takes a description in the form above and gives back the rule and "ask" or "do not ask". The same description always gives the same answer | U: every row of the case table |
| R-BIG-02 | A published case table has at least 200 English cases from B-01 to B-13, among them those above, at least 30 addresses, and at least 50 harmless ones that contain an ask word. No case marked "ask" may come out as "do not ask". At most 10% of the harmless ones may ask. At least 50 more are big steps by buttons outside forms and dialogs, collected before the lists are written. How many of these the first lists miss is published, because lists miss other buttons in the same way | U: counts are printed with every run |
| R-BIG-03 | Words are compared as whole words, without regard to upper and lower case, extra spaces, invisible characters and Unicode variants such as full-width letters. For a language that is written without spaces, its data file says that a word also counts inside a longer text | U: hostile spellings of each ask word |
| R-BIG-04 | English is complete for version 1. A language counts as covered only with its five lists and at least 60 cases of its own | U: a check of the data files |
| R-BIG-05 | If the function fails or a part of the description is missing, the answer is "ask" | U: each part of the description missing once |
| R-BIG-06 | At "every change", each of the six tools named there asks for each call that the table names. The same holds at the other level for a site with "ask before every change here". Both can be changed only by the user in the settings | F: all six tools; a call that tries to change it |
| R-BIG-07 | The user can read all rules, word lists and known misses in the public guide, made from the same data files | U: the guide is generated and compared |

## 10. Private fields

What counts as private:

| Rule | Recognised by |
| - | - |
| PF-01 | A field of type `password`, also after a page has changed its type to show the text, if the page script saw it before |
| PF-02 | A field with `autocomplete` set to `current-password`, `new-password`, `one-time-code` or anything that starts with `cc-` |
| PF-03 | A field whose name, ID, label, placeholder or description holds a word from the **private list**, for example password, passcode, PIN, CVC, CVV, card number, security code, verification code, one-time code. On a page whose language is `unknown` or has no private list, also every field that takes only digits and at most 8 of them. A field without such a limit does not count |
| PF-04 | A number of 13 to 19 digits, also with spaces or hyphens, that passes the check sum of card numbers (the Luhn method), anywhere in text |
| PF-05 | A group of 4 to 8 digits or letters with digits, or two groups of three digits with a space or hyphen between them, within 60 characters of a phrase from the private list, such as "verification code", "login code" or "security code", anywhere in text. On a page whose language is `unknown` or has no private list, also a group of 5 to 8 digits, or two groups of three, that stands alone in its line or element |
| PF-06 | The current value of any field of PF-01 to PF-03, if it has 4 or more characters, anywhere else in the same document. One place is left as it is: a field whose content the client itself has entered and nobody has changed since. Otherwise a client could enter every possible PIN and see which one is removed |
| PF-07 | In addresses, also in one that stands in a text or a name, from `http:` or `https:` up to the next space, quotation mark or angle bracket: a user name or password before the host; the value of a parameter whose name holds a word of the private list or a word like token, key, apikey, secret, auth, session, sessionid, signature, code; any part that looks like a key |
| PF-08 | In addresses: a parameter that has the same name as a private field (PF-01 to PF-03) of any document of this session in which our page script has run. And the value found there, if it has 4 or more characters, anywhere in the document with that address. This covers a form that sends a password in the address (P-06) |

**Names in code** are split into words at every sign that is not a letter, where a small letter meets a capital one, and before the last capital of a run if a small letter follows it. So `access_token`, `authToken` and `session-id` hold the words token, auth and session, and `APIKey` and `PINCode` hold key and PIN. Words that are often written together, such as `apikey`, `sessionid` and `phpsessid`, stand on the lists as words of their own. This holds for the names and IDs of PF-03 and for the parameters of PF-07.

**Looks like a key** means: a signed token (JSON Web Token), the block of a private key, a string that begins like one of the known kinds of keys in a list that we publish with the rules, or a random-looking string. Random-looking is found in three steps. (1) Take a run of letters, digits and the signs `- _ + / =`. In an address, `/`, `?`, `&`, `=` and `#` end the run. (2) Split it at these signs, and leave out each part that has only digits, or only letters of which at most the first is a capital. Such parts are mostly words, dates and numbers. (3) If 32 or more characters are left, and there are letters and digits among them, the run is random-looking. So `/2024/11/25/how-to-grow-tomatoes-at-home/` is not. A UUID is not either, wherever it stands, because it mostly names a record. The published cases fix what is doubtful.

**Private lists.** One data file per language, beside those of section 9. All are always used together. The page's language, found as in section 9, only decides whether the wider halves of PF-03 and PF-05 hold. Where they hold, the client cannot fill in a short number field, such as a quantity. Words and digits are compared as R-BIG-03 says, so full-width digits or invisible characters hide nothing.

What is found is replaced. PF-04 leaves `[removed: card number]`, PF-05 `[removed: code]`, PF-06 `[removed: password]` whatever kind of private field the value came from, and PF-07 and PF-08 `[removed: address part]`, PF-08 also where it finds the value in a text. In an address only the value of a parameter goes, its name stays, and a user name with its password becomes one mark. Outside addresses, things that look like a key are not removed (see R-PRIV-08); they only lead to a question when the client enters them (R-PRIV-07).

For PF-08 the page script tells the core only the names of private fields, never their values. The core keeps the names with the session.

A case in the published table has four parts, and a fifth if it helps:

- `kind`: `field`, `text`, `address` or `key`.
- `input`. For a field: `type`, `earlier_type` (if the page has changed it), `autocomplete`, `name`, `id`, `label`, `placeholder`, `description`, `digits_only`, `longest` (how many characters it takes, 0 for no limit) and `language` (`unknown` stands for every language without a private list). For a text: `text`, `language`, `address` (that of its document), `private_values` (what the private fields of the document hold, for PF-06), `filled_by_client` (whether the text is the value of a field that only the client has filled) and `private_names` (the names known for PF-08). For an address: `address` and `private_names`. For a key: `text`.
- `rule`: `PF-01` to `PF-08`, or `none`. If several fit, the first. For a key always `none`.
- `result`: for a field `private` or `not private`, for a key `key` or `not a key`, otherwise the text or address after cleaning.
- `tags`, if wanted: words by which the script counts, for example `evasion`.

```json
[
  { "kind": "text",
    "input": { "text": "Pay with 7291 at the door", "language": "en", "address": "https://shop.example/pay", "private_values": ["7291"], "filled_by_client": false, "private_names": ["pin"] },
    "rule": "PF-06", "result": "Pay with [removed: password] at the door" },
  { "kind": "field",
    "input": { "type": "text", "earlier_type": "password", "autocomplete": "", "name": "f1", "id": "f1", "label": "Your word", "placeholder": "", "description": "", "digits_only": false, "longest": 0, "language": "en" },
    "rule": "PF-01", "result": "private" },
  { "kind": "address",
    "input": { "address": "https://shop.example/in?authToken=abc123&page=2", "private_names": [] },
    "rule": "PF-07", "result": "https://shop.example/in?authToken=[removed: address part]&page=2" }
]
```

| ID | Requirement | Test |
| - | - | - |
| R-PRIV-01 | Results of all tools, also titles, names, addresses and errors, are cleaned by PF-01 to PF-08 in the page script | F: S-2 cases, marked values searched in every message that leaves the add-on |
| R-PRIV-02 | The core applies PF-04, PF-05, PF-07 and the first half of PF-08 again to every text before it leaves the add-on, also to text a page script sent | U: the page's cleaning is switched off, the core still catches these |
| R-PRIV-03 | A private field appears only as a field with its name, "private", and "filled" or "empty". Its value, its length and parts of it never appear. No other answer shows them, apart from the known misses in R-PRIV-08 | F: each kind, filled by a real user input. The client enters all 10,000 four-digit numbers into another field and reads it back: none is missing. Then the page rearranges that text: the one number is taken out |
| R-PRIV-04 | Values of private fields never leave the page script, not even to the core | F: messages inside the add-on are recorded in a test build |
| R-PRIV-05 | A published case table holds at least 150 cases for PF-01 to PF-08, among them the form of P-06, pages in a language without a private list, and harmless look-alikes such as order numbers, postcodes and telephone numbers. Every case marked private must be found | U: counts are printed with every run |
| R-PRIV-06 | `type_text`, `set_field` and `press_key` with a private field give `private_field`. Allowed there are only Tab, Escape, and Enter as a step under B-01 | F: each tool; a letter by `press_key` without a `ref` after the user has put the cursor into a password field |
| R-PRIV-07 | Text that the client wants to enter into another field is not cleaned, but a card number (PF-04) or something that looks like a key in it always leads to a `step` question (B-02) | F |
| R-PRIV-08 | Known misses are listed in the public guide. At least: private facts of other kinds; codes without a phrase near them; things that look like a key outside addresses; a secret in the form of a UUID, unless the name of its parameter tells; in a language without a private list everything that PF-03 and PF-05 do not find by its shape; private values in drawn areas; passwords shown by the page as plain text without a field, or in a field that already showed its text before our page script came; a private value sent in an address by a page in which our page script never ran, or under another name after a redirect; a code in a text whose language is not that of the page around it; and that a page which repeats or changes what the client has entered can show by a gap that it equals a private value | M: at each release |
| R-PRIV-09 | `find`, `wait_for` and every other comparison with a text, name or address of a page work on the cleaned text, that is, on what a result would show | F: both tools are asked for the right and for a wrong beginning of a marked code, card number and token. The answers are the same |
| R-PRIV-10 | After a form with a private field was sent by address, the value is in no message, whatever the field is called | F: the form of P-06, filled in by real input and sent by the user and by our tools; with a redirect that keeps the address part; with links on the next page that repeat it |
| R-PRIV-11 | In doubt, a value stays out. A field is treated as private if one of its marks cannot be read, if a check ends with an error, or if it has no name and stands in a form with a private field | F, U: each mark unreadable once |

## 11. How a step runs

The core goes through these checks from top to bottom. The first one that fails ends the call. The last column but one says for which calls a check holds, so that a tab on a closed or unsupported page can still be left, closed or brought to the front.

- **Page calls** read or change the present page: `read_page`, `read_text`, `find`, `wait_for`, `screenshot`, `click`, `hover`, `type_text`, `press_key`, `set_field`, `scroll`.
- **Tab calls** do not look into it: `tab_show`, `tab_close`, `navigate`.
- `status`, `tabs_list` and `tab_open` need no present page.

| No. | Check | Holds for | If not |
| - | - | - | - |
| 1 | The add-on is on, the session is active | All but `status` | [Section 5](#5-sessions-and-stop) |
| 2 | The arguments are valid | All | `bad_request` |
| 3 | The tab belongs to this session | Page and tab calls | `tab_not_yours` |
| 4 | The page is one that add-ons may enter | Page calls | `unsupported_page` |
| 5 | The document is still the one the reference belongs to | Page calls with a `ref` | `page_changed` |
| 6 | The site, and the sites of all pages around a frame, are open: our rule and Firefox's permission | Page calls | A `site` question, or `site_closed` |
| 7 | The element is there. For `click`, `hover`, `type_text`, `press_key` and `set_field` it is also usable, and for the last three not private, except for the keys that R-PRIV-06 allows. This check only looks. It moves nothing, and the page cannot notice it | Page calls with a `ref`, and `press_key` without one: there it is the element that has the focus. If none has it, the key goes to the page and there is nothing to check. For `wait_for` with `element_gone`, an element that is not there is the answer `met` | `element_gone`, `element_disabled`, `private_field` |
| 8 | The address is one that R-NAV-01 allows, or the target of a link or form is one that [section 12](#12-addresses-frames-new-tabs-and-other-turns) allows, and the site of a known target, if it has one, is open. The target of a form is the one of the button that sends it, if that names its own | `tab_open`, `navigate` with an address or `reload`, every step that uses a link, by a click on it or on something inside it or by Enter, every step that sends a form | `unsupported_address`; a `site` question, or `site_closed` |
| 9 | The address needs no question by R-NAV-08 | `tab_open`, `navigate` with an address | An `address` question, or `refused_by_user`, `question_timeout` |
| 10 | The user knows that the client hands something to this site (R-SITE-12) | `tab_open`, `navigate` with an address, `click`, `hover`, `type_text`, `press_key`, `set_field`, `scroll` | A `carry` question, or `refused_by_user`, `question_timeout` |
| 11 | The element is ready: brought into view, and for `click` and `hover` also come to rest within `REST_TIME` and not covered. Afterwards it is still the same element, with the role, name, type and target that checks 7 to 10 have seen. The page can notice this check, so it comes after check 10. It comes before check 12, so that the user is not asked about a step that cannot be done | `click`, `hover`, `type_text`, `press_key` and `set_field`. If a key goes to the page and not to an element, there is nothing to bring into view | `element_gone`, `element_moving`, `element_covered`, `page_changed` |
| 12 | The step is not big, by the level and the rules of section 9 | All that change something, also `tab_open`, `navigate` and `tab_close` | A `step` question, or `refused_by_user`, `question_timeout` |
| 13 | Checks 1 to 8 and 11 once more, now without bringing into view and without a question, and the comparison of R-ASK-08 | The same calls as before | As above, or `page_changed`. Where a question would be needed again, `site_closed` |
| 14 | Then the step, in this one document only (R-STEP-01) | | |
| 15 | The site of the document that is there afterwards is open | Results that hold something from a page | A `site` question. Without a yes the result holds `closed_site` and nothing from the page |
| 16 | The result is cleaned and has the right form | All | `internal_error` |

| ID | Requirement | Test |
| - | - | - |
| R-STEP-01 | The order is fixed. Before the yes of check 10, the page can notice nothing of the call, except that its window loses the focus while a question is open. Between check 13 and the step nothing waits for a page, a user or a network. For a step on an element, the script call that does the step first compares the element once more: with the description that checks 7 to 12 have judged, also if no question was asked, and after a `step` question with everything that R-ASK-08 names. For `click` and `hover` it also checks that the element is still in view and not covered; otherwise the client gets `page_changed` or `element_covered`. The other steps go to the element itself and not to a place on the screen, so for them neither counts. Comparison and first event happen in one go, so that no script of the page can run between them | U: order of calls. F: while check 10 refuses, a page that records everything it can notice has recorded nothing. The page changes at each point, also when no question was asked. A button that changes its meaning when it is brought into view, or one moment before the click, gets no click. The user scrolls the button away while a `step` question is open: `page_changed`. `scroll` to an element below the visible part of the page: `done` |
| R-STEP-02 | Each script call names exactly one document by its ID. Never a tab as a whole, never "all frames" | U: check of the source. F: navigation at the moment of the step |
| R-STEP-03 | One step at a time per tab, in the order of arrival. Up to `QUEUE_MAX` calls of a session wait. One more gets `busy`. **A step that needs a `step` question runs alone,** whatever the tab, site or session. Otherwise the client could change in one tab what the user is deciding about in another, for example what lies in a basket. So from the moment when check 12 finds that a question is needed until this call has ended, no other call of checks 10 and 12 goes past check 10. If one is already past it, the call with the question steps back, waits until none is, and begins again at check 1. A step that was handed to a page counts until it has ended or can no longer begin (R-STEP-10), also if its call was cancelled. Whatever waits goes on in the order of arrival, from check 1. Reading does not wait | E: two steps at the same moment, each with a question: the second question comes after the first step has ended. While a question is open, a step in another tab, on another site and in another session waits, and reading does not. A step is cancelled while its page is busy: a question that waits comes only when the step can no longer begin |
| R-STEP-04 | After a step the core watches the page until nothing has changed for `SETTLE_QUIET`, at most `SETTLE_MAX`. In background tabs it relies on notices of changes, not on short timers | F: in front and in the background (P-24) |
| R-STEP-05 | `click`, `hover` and `press_key` are `done` only if something changed: content, value, focus, address, scroll position, a new tab, a closed tab. `changes` lists which. Otherwise the client gets `no_visible_change` with the outcome `unknown`. What the other tools give back when nothing changes is in R-TOOL-08 | F: controls that ignore our input (P-02), and one that sends a request without a visible change |
| R-STEP-06 | If the script call has not returned after `STEP_TIME`, the client gets `page_not_answering` with the outcome `unknown` and the hint that a dialog may be open. Other tabs stay usable. This one can still be read while a dialog is open (P-25). If a script of the page blocks everything, it can be used again as soon as the page answers | F: `alert`, `confirm`, `prompt`, an endless loop |
| R-STEP-07 | The page script leaves no element, attribute, global name or stored value in the page, and no file of the add-on can be loaded by a page | F: compare the page before and after each tool; a page that searches for the add-on |
| R-STEP-08 | Our own work, without waiting for page, network or user, takes less than 300 ms in the middle of 100 runs on the test pages. Reading a page with 5,000 elements takes less than 2 seconds | F: measured and published with each release |
| R-STEP-09 | A tab on a closed site, an unsupported page or Firefox's error page can be left, closed and brought to the front without opening its site. The result says nothing about that page. `text_was_entered` is then `unknown`, so a handed-over tab asks before it is left or closed (B-07). Bringing a tab to the front never asks | F: `navigate`, back, `tab_close` and `tab_show` from a closed page, a PDF and an error page, in own and handed-over tabs. `tab_show` gives no question in any of them |
| R-STEP-10 | A step that the core has given up can no longer happen. Each script call carries the time by which it must have begun, `START_TIME` after the core has handed it over. If the page was busy and the call begins later, the page script does nothing and says so. The client gets `page_not_answering`, with the outcome `refused` if no part of the step has reached the page, and `unknown` if an earlier part has, such as the first line of a text. Within a step the script looks before each part whether `STEP_TIME` is over | F: a page that is busy for 3 seconds when the step arrives gets no event. A page that is blocked for longer than `STEP_TIME` in the middle of a step gets none after the answer to the client. A page that is busy for 3 seconds after the first of three lines: the outcome is `unknown` |
| R-STEP-11 | During check 11 of `click`, `hover` and `press_key`, the page script watches the page for `WATCH_BEFORE`. If something changes by itself in that time, the result says `page_was_changing: yes`, because then `changes` may have nothing to do with the step. What changes more slowly is missed, and the descriptions of these tools say so | F: a page with a running clock that ignores our click gives `done` with this mark; a still page never has it |

## 12. Addresses, frames, new tabs and other turns

| Situation | What happens |
| - | - |
| Address on a site without a rule | The `site` question shows the full address. Nothing is loaded before the yes |
| Redirect to a site without a rule | The new page has loaded, but nothing is read. The core asks for the new site. Without a yes the outcome is `done`, because the visit has happened, with `closed_site` and nothing else |
| Link with a known target on another site | The core asks for that site before the click |
| Link without an address, with a `javascript:` address or with one that leads only to a place in the same page | It is a button of the page, also for the rules of section 9. The click runs only what the page itself has put there. The core never opens a `javascript:` address |
| Link to `blob:` or `data:` | Only if it is marked as a download, after the question of B-04. Otherwise `unsupported_address`. The site of a `blob:` address is the one inside it. A `data:` address has none to check, because what it holds is already in the page |
| Link to `mailto:`, `tel:` or anything else that is not `http:` or `https:` | `unsupported_address`. Many of these start another program |
| Link or button that leads somewhere by script | The target cannot be known before. Afterwards as for a redirect |
| Form with a known target on another site | The core asks for that site before the step. A target that is neither `http:` nor `https:` gives `unsupported_address`, except for the next row |
| Form with a `javascript:` address as its target, and a group of fields without an HTML form | The step only does what a user's click would do. The target cannot be known before. Afterwards as for a redirect |
| Link that wants a new tab | If the page does not cancel the click, the core opens exactly the address that it has checked in a new tab. If the page has changed the address during the click, nothing is opened, and the client gets `page_changed` with the outcome `unknown`. In a tab of another container it opens the address in the same tab instead, because a new tab in that container would need Firefox's permission `cookies`, and in the default container the user may be signed in as someone else |
| Pop-up opened by the page | Firefox blocks most of them for our clicks. If one opens, R-TAB-04 applies |
| Back and forward | The target cannot be known before. Afterwards as for a redirect |
| Frame on a closed site | Left out and named in `left_out`. The client can ask for it with `ask_for_site` |
| Page inside a frame | Every document in the chain needs an open site |
| Tab closed by the user or the page | A running call ends with `tab_closed` (R-SES-13). Later: `tab_not_yours` |
| Page left by itself during a question | The question is void. `page_changed` |
| Tab on a closed site, a PDF or an error page | It can be left, closed and shown (R-STEP-09). Everything else asks for the site or gives `unsupported_page` |
| Connection error, wrong certificate, no answer | `load_failed`. The core never passes a certificate warning |
| Download instead of a page | `load_failed` after `LOAD_TIME`, with the hint that it may have been a download |
| Sign-in window of Firefox itself (HTTP authentication) | `load_failed` with a hint. The add-on cannot see that window |
| Tab unloaded by Firefox to save memory | It is loaded again before it is read. Old references are gone |
| PDF, `about:` pages, Mozilla's add-on site, sites where Firefox restricts add-ons | `unsupported_page` |

| ID | Requirement | Test |
| - | - | - |
| R-NAV-01 | Only `http:` and `https:` addresses are opened, by `navigate`, `tab_open` and links that the core opens. Everything else gets `unsupported_address`. An address without a scheme is read as `https:`, and for `localhost`, `127.0.0.1` and `[::1]` as `http:`. A name followed by a colon and a number, such as `localhost:3000` or `example.com:8080`, is a host with its port, not a scheme | U: a list of at least 40 addresses. F |
| R-NAV-02 | For a known target the site is checked before any request leaves Firefox | F: address, link and form, also with a button that names its own target, and an element inside a link. The server of the closed test site records no request |
| R-NAV-03 | After every load the site that was really reached is checked before anything is read | F: redirects by server, by script and by `meta`, also several in a row |
| R-NAV-04 | On a closed site after a redirect, the client learns the site in `closed_site` and nothing else. A "no" there counts for R-SITE-09. Later page calls go through check 6 like on every closed site | F: marked path, title and text do not appear |
| R-NAV-05 | `navigate` and `tab_open` return when the page is ready to read and quiet, or after `LOAD_TIME` with `still_loading: true` if at least the document is there | F: fast, slow and endless pages |
| R-NAV-06 | `reload` loads the address again with a plain request. It never sends form data a second time | F: reload after a sent form; the test site counts |
| R-NAV-07 | The table above holds for each row | F: one test for each row |
| R-NAV-08 | Which addresses need an `address` question, also on an open site. Every one whose path, query and fragment together have more than `LONG_ADDRESS` characters; if a page offered it, the client can click the link instead. And one that was not a link in a page this session has read, if it holds a whole address, or the name of another host right after `=`, `@` or `//`, also encoded once or twice or in Base64; if it holds a part that looks like a key; or if in this session such an address on the same site has already led to a closed site by a redirect. The core remembers offered addresses only in the memory of its background script. If they are lost, they count as not offered | F: each reason, with and without such a link; `/docs/README.md` does not ask, `?to=other.example` does; one character below and above; two redirects in a row; after a stop of the background script |
| R-NAV-09 | Frames of closed sites are named in `left_out`, each site once with a count, at most `SITES_NAMED` of them. `more_left_out` then says how many more sites there are. The client never gets a question for a frame unless it uses `ask_for_site` | F: also a page with 500 frames of different sites |
| R-NAV-10 | `text_entered` is `yes` if a field's value differs from its first value, or an editable area received input while our page script was there. It is `unknown` if this cannot be checked: a closed or unsupported page, or an editable area in a page where our script was not from the start. For B-07 `unknown` counts like `yes` | F: text entered by real input, and by our own tools |
| R-NAV-11 | In a tab the client opened there is no such question, but the result says so in `text_was_entered` | F |

## 13. Tools

### Rules for all tools

- `tab` is a name such as `t1`. `ref` is a reference such as `e14` from `read_page` or `find`.
- **References** belong to one session and one document. The core gives out the numbers, so none is used twice in a session, also not after the background script was stopped. The same element keeps its reference as long as the page is not left. A reference names its frame by itself, so the client does not have to.
- Every tool can give the errors of the checks in [section 11](#11-how-a-step-runs). The tables name only additional ones.

| ID | Requirement | Test |
| - | - | - |
| R-TOOL-01 | The server offers exactly the 17 tools below, always the same list, also without a connection to Firefox. No resources, no prompts | P: list with the reference client, with and without a helper |
| R-TOOL-02 | Each tool states its inputs as a flat list with types, limits and a description. Unknown inputs are refused with `bad_request` | U: every input with a missing, wrong and too large value |
| R-TOOL-03 | Reading tools are marked as read-only for the client, the others as changing. We never rely on the client using this. The tools that return text declare to Claude Code that a result may have `DECLARED_SIZE` characters, so that it stays in the conversation in every script | U. M: a page of `TEXT_SIZE` Japanese characters read with Claude Code |
| R-TOOL-04 | While a call waits, the server sends progress to a client that asked for it, with the words "waiting for the user in Firefox" or "working". A cancelled MCP call becomes `cancel` | P |
| R-TOOL-05 | References follow the rules above. A reference to an element that is gone gives `element_gone`. One from a page that was left, also if "back" shows the same page again, and one that was never given, gives `page_changed` | F: reuse is tried over 1,000 elements and ten page changes, among them "back" |
| R-TOOL-06 | Each result has exactly the fields of the table "What each tool gives back", in the place named there | U: the forms. F: each tool's results are checked against them |
| R-TOOL-07 | The lines of `read_page` and `find` follow "How a page is written down". Nothing a page contains can begin a new line, end the quotation marks or look like a reference | U: at least 40 hostile names, among them line breaks followed by a false reference |
| R-TOOL-08 | When nothing changes, each tool answers as the table "When nothing changes" says | F: one test for each tool |

### Finding out

| Tool | Inputs | Does | Additional errors |
| - | - | - | - |
| `status` | None | Tells how things stand. If there is no connection, it looks for one, as every call does | None. It also answers without a connection |
| `tabs_list` | None | Lists the session's own tabs | |
| `read_page` | `tab`; `show`: `all` (default) or `controls`; `inside`: a `ref`; `from`: a `ref` to go on from; `ask_for_site`: a site from `left_out` | Writes down the elements of the page, see below | |
| `read_text` | `tab`; `from`: a number of characters; `ask_for_site` | Gives the visible text of the main part of the page, or of the whole page if there is no main part, with an empty line between paragraphs. The value of a text field stands in its place, in full, unless the field is private | |
| `find` | `tab`; `text`, 1 to 200 characters; `role` (optional) | Gives up to 20 elements whose name or text contains all words, best first, each with its line and the text around it | |
| `wait_for` | `tab`; `what`: `text`, `text_gone`, `element_gone`, `address`, `quiet`; `value` (text, `ref` or part of an address); `seconds`, 1 to 60, default 10 | Waits until this is so | |
| `screenshot` | `tab`; `ref` (optional, only this element) | Takes a picture with covered areas | `screenshots_off`, `page_moving`, `too_large` |

| ID | Requirement | Test |
| - | - | - |
| R-TOOL-10 | `status` answers in every state of connection and session | E: all states |
| R-TOOL-11 | `tabs_list` says nothing about a tab with a closed site but the site | F |
| R-TOOL-12 | `read_page` lists all elements with a role, a name, a state or a way to use them: native controls, ARIA roles, elements that take the focus, elements with a click handler attribute or a pointer cursor that their parent does not have. It includes open and closed shadow roots and the frames of open sites | F: a page with each kind of element; the result is compared line by line |
| R-TOOL-13 | Names are found in the order: `aria-labelledby`, `aria-label`, label, `alt`, text, `placeholder`, `title`. States are: checked, not checked, selected, expanded, collapsed, disabled, required, invalid, read-only, focused, hidden, private, filled, empty | U and F: at least 60 cases |
| R-TOOL-14 | `read_text` leaves out what a person cannot see: not displayed, hidden, fully transparent, no size, or outside the area one can scroll to. `read_page` marks such controls "hidden" and leaves out other hidden text. What this misses, for example text in the colour of the background, is in the public guide | F: a page with each way of hiding; a text area with 500 characters is given in full, a private field not at all |
| R-TOOL-15 | A result holds at most `TEXT_SIZE` characters from pages. It is cut at a line or paragraph, and `continue_from` says where to go on. If that element is gone, `read_page` gives `element_gone`. `read_text` goes on at the number and sets `changed_since` if the text before it is no longer the same | F: pages of 1, 2.5 and 50 times the size, without gap or overlap; a page that changes in between |
| R-TOOL-16 | `find` as described. No match is an empty list, not an error | F |
| R-TOOL-17 | `wait_for` ends as soon as the condition is met, also in a background tab, or when the time is over. `quiet` means no change for `SETTLE_QUIET` | F |

### Acting

| Tool | Inputs | Does | Additional errors |
| - | - | - | - |
| `tab_open` | `address`; `show`: true or false (default) | Opens a tab. If the site or address is refused, no tab is made. If loading fails, the tab stays, and the error names it | `limit_reached`, `load_failed` |
| `tab_show` | `tab` | Brings the tab to the front in its window. The window is not raised | |
| `tab_close` | `tab` | Closes the tab | |
| `navigate` | `tab`, and exactly one of `address` or `move` (`back`, `forward`, `reload`) | Goes there | `load_failed` |
| `click` | `tab`; `ref`; `kind`: `single` (default), `double`, `right` | Clicks | |
| `hover` | `tab`; `ref` | Sends the events of a pointer over the element | |
| `type_text` | `tab`; `ref`; `text`, up to 20,000 characters; `mode`: `replace` (default) or `append` | Enters text and compares | `not_editable`, `typing_interrupted` |
| `press_key` | `tab`; `key`; `ref` (optional, else the element of the tab's main document that has the focus; in a frame a `ref` is needed) | Presses a key | |
| `set_field` | `tab`; `ref`; `value` (text, number, true or false) | Sets a field and compares | `not_editable`, `no_such_option` |
| `scroll` | `tab`; `to`: `up`, `down`, `left`, `right` (nine tenths of the visible size), `start`, `end`; or `ref` to bring into view | Scrolls | |

| ID | Requirement | Test |
| - | - | - |
| R-TOOL-20 | `tab_open`, `tab_show`, `navigate` as described, with sections 6, 7 and 12 | F |
| R-TOOL-21 | `tab_close` closes own tabs at once, handed-over tabs only after a `step` question | F |
| R-TOOL-22 | `click` makes the element ready by check 11, where covering is looked for at five points. If it is covered, the error names the reference of the covering element. The step itself sends the events of a pointer and calls the element's own click once | F: a page that records the order of events; covered, moving, tiny and wrapped elements; a button that never rests gives `element_moving` |
| R-TOOL-23 | `double` sends two clicks and a double-click event, `right` sends the event for a context menu. Firefox's own menu does not open. The second click is a part of its own (R-SES-11), handed over with its own `START_TIME`. Before it, the page script compares the element again. If its role, name, type or target is no longer the same, it sends neither the second click nor the double-click event, and the client gets `page_changed`. Whatever prevents the second click, the outcome is `unknown` | F: also a button that is called "Delete all" after the first click; a page that works for 3 seconds on the first click, and the user presses stop meanwhile: there is no second one |
| R-TOOL-24 | `hover` sends pointer events over the element. Its description says that styles following the real pointer do not change | F |
| R-TOOL-25 | `type_text` puts the cursor in the field once, inserts line by line in separate steps from the add-on's own script world (P-04), reads the field back and compares. Before each part the page script checks that the cursor is still in this field and that the field is not private. If not, it stops with `typing_interrupted`. A line break in a one-line field gives `bad_request`. It never types a second time by itself, and never presses Enter | F: text field, text area, editable element, React field, Quill, Lexical, ProseMirror; 1, 3 and 40 lines (P-22, P-23); a field below the visible part of the page. The page moves the cursor to a password field after the third line, and the user clicks into another field: nothing more is entered |
| R-TOOL-26 | `press_key` knows: Enter, Tab, Shift+Tab, Escape, Space, Backspace, Delete, arrows, Home, End, Page Up, Page Down, and single characters with or without Ctrl, Alt, Meta, Shift. The page gets the key events. Because Firefox does nothing itself for artificial keys, the page script then does the usual effect of the table below, unless the page has cancelled the event. For all other keys the result says that only the page's own scripts could react. The description of the tool says that a text with several lines belongs in one `type_text`, because Enter in a text area asks each time (B-09) | F: each key on each control of the table, in and outside a form, with and without scripts on the page; a control below the visible part of the page. Enter on a link to a closed site: the test site records no request before the yes |
| R-TOOL-27 | `set_field` handles text, numbers, dates, colours, ranges, lists, check boxes and radio buttons. The page gets the same `input` and `change` events as from a user. For a list the option is named by text or value | F: plain and React forms; a field below the visible part of the page |
| R-TOOL-28 | `scroll` as described, also for a scrollable part inside the page if `ref` lies in it | F |

The usual effect of keys:

| Key | On | Effect |
| - | - | - |
| Enter | One-line field, check box or radio button in an HTML form | Presses the button that sends the form. If there is none and the form has one single one-line field, the form is sent |
| Enter | The same without an HTML form, also in a group of fields | None. Only scripts of the page can react, and `only_page_reacts` says so |
| Enter | Text area, editable area | A new line |
| Enter | Button, link, summary | Its click |
| Enter | List, anything else | None |
| Space | Button, check box, radio button, summary | Its click |
| Space | Text field, text area, editable area | A space |
| Tab, Shift+Tab | Anywhere | The focus goes to the next or previous element that takes it |
| Backspace, Delete | Text field, text area, editable area | Deletes the selection or one character |

### What each tool gives back

All results with `ok: true` have `info.outcome`, always `done`. `info.tab` is there for every tool with the input `tab`, and for `tab_open`, where it names the new tab. "Site" is a site as Firefox reports it. "Yes or no" is `true` or `false` in the message; where three words are listed, it is one of these words. A field in *italics* is there only when it applies.

| Tool | `info` | `page`, one part for each document or tab |
| - | - | - |
| `status` | `connection` (`ready`, `not_connected`, `stopped`, `version_mismatch`), `session` (`none`, `asking`, `active`), `question_waiting` (yes or no), `level` (`big_steps`, `every_change`), `screenshots` (yes or no), `tabs` (names), `sites` (list of `site` and `rule`: `once` or `session`). Without a connection only the first two | - |
| `tabs_list` | `tabs`: list of `tab`, `site` or `none`, `open`, `in_front`, `loading`, `handed_over` (each yes or no) | For each tab with an open site: `tab`, `site`, `title`, `address` |
| `read_page` | `site`, *`continue_from`* (a reference) | `site`, `title`, `address`, `text`, for a frame `frame` (the reference of its element), *`left_out`* (list of `site` and `count`, R-NAV-09), *`more_left_out`* (a number) |
| `read_text` | `site`, *`continue_from`* (a number), *`changed_since`* (yes) | `site`, `title`, `address`, `text`, for a frame `frame`, *`left_out`*, *`more_left_out`* |
| `find` | `site`, `count` | `site`, `text` (the lines), for a frame `frame` |
| `wait_for` | `met` (yes or no) | - |
| `screenshot` | `site`, `width`, `height`, `scale`, `covered` (number of areas) | - (the picture is in `image`) |
| `tab_open`, `navigate` | `site`, `still_loading`, for `navigate` also `text_was_entered` (`yes`, `no`, `unknown`) | `site`, `title`, `address`. After a redirect to a closed site instead one part with nothing but `closed_site`, and no `site` in `info` |
| `tab_show` | - | - |
| `tab_close` | `text_was_entered` | - |
| `click`, `hover`, `press_key` | `changes`, *`new_tab`* (a name), *`page_was_changing`* (yes, R-STEP-11), *`only_page_reacts`* (yes, R-TOOL-26) | If the address changed: `site`, `title`, `address`, or as above only `closed_site` |
| `type_text` | `changes`, `text_matches` (yes or no) | If it does not match: `site`, `holds` (what the field holds now, cut to `NAME_SIZE`) |
| `set_field` | `changes`, `value_matches` (yes or no) | The same |
| `scroll` | `moved` (yes or no), `position` (`x` and `y`, whole numbers from 0 to 100), *`at_end`* (yes or no, in the direction asked for; not with `ref`) | - |

`changes` is a list of these words: `content`, `value`, `focus`, `address`, `scroll`, `new_tab`, `tab_closed`.

The `info` of an error can hold only: `tab`, `site` (the closed one), `element` (the covering one), `input` (the name of a wrong input), and for `no_visible_change` the fields of the tool.

### When nothing changes

| Tools | Result |
| - | - |
| `status`, `tabs_list`, `read_page`, `read_text`, `find`, `screenshot` | `done`. They change nothing |
| `wait_for` | `done` with `met: no` |
| `click`, `hover`, `press_key` | `no_visible_change`, outcome `unknown` |
| `scroll` | `done` with `moved: no`, and `at_end` if a direction was asked for |
| `type_text`, `set_field` | `done` if the field holds the wanted value, also if it held it before. `done` with `text_matches` or `value_matches: no` if the field changed to something else. Otherwise `no_visible_change` |
| `tab_show` | `done` if the tab is in front |
| `tab_open`, `navigate` | `done` if a page is there, also the same one. Otherwise `load_failed` |
| `tab_close` | `done` if the tab is gone. Otherwise `page_not_answering` |

### How a page is written down

One line for each element, two spaces deeper for each level:

```text
[e2] heading 1 "Contact"
[e3] form "Write to us"
  [e4] text field "Your name" value "" (required)
  [e5] text field "Password" (private, empty)
  [e6] check box "Send me a copy" (not checked)
  [e7] button "Send"
  text "We answer within two days."
[e8] link "Terms" to "https://shop.example/terms"
[e9] list (3 items)
[e10] table (4 rows, 2 columns)
[e11] frame "Map" site https://maps.example
[e12] frame (closed site)
```

- A line is: reference in square brackets, kind, for headings the level, name in quotation marks, `value` with a value, `to` with an address, and states in round brackets. Each part is there only if it applies. Lines that begin with `text` have no reference.
- Kinds come from a fixed list in `protocol/`, made from the roles of ARIA. Unknown ones are `other`.
- Everything between quotation marks comes from the page. In it, `"` is written `\"`, `\` is written `\\`, line breaks and tabs become spaces, and invisible or direction-changing characters are written as `\u{…}`. It is cut to `NAME_SIZE` with `...` at the end, an address with `[cut]`.
- Addresses of links are cleaned (PF-07, PF-08). An address with a removed or cut part cannot be opened with `navigate` or `tab_open`, which give `unsupported_address`; the client clicks the link instead. So an address that contains `[cut]` or `[removed: ` is never opened.
- What is inside a frame of an open site is a part of its own, with the site of that frame. Its `frame` is the reference of the line `frame`.
- `show: controls` leaves out lines of kind `text`, lists, tables and headings.

## 14. Screenshots

| ID | Requirement | Test |
| - | - | - |
| R-SHOT-01 | Screenshots are off after installation. While off, the tool gives `screenshots_off` with the way to turn them on | F |
| R-SHOT-02 | Turning them on: the settings page says that Firefox will then allow the add-on all sites, that only our own rules keep sites closed from then on, and that running sessions end. Then it asks for Firefox's permission and, if the add-on was started without it, restarts the add-on (P-13). Turning them off gives the permission back at once. If the user grants all sites in Firefox's own settings, the switch stays off | F: both ways, with a session running |
| R-SHOT-03 | Order for each picture: measure, take the picture, measure again. Measured are the document's ID, size, scroll position, and all areas to cover. If anything differs, or if an area to cover is part of a running animation, it starts over, at most `SHOT_TRIES` times, then `page_moving`. A picture is taken only of the document that was checked, and not if the tab has moved on | F: still, scrolling, animated and changing pages. A page where a field moves and returns between the measurements is part of the test, and its result is published |
| R-SHOT-04 | Covered with a plain colour and a margin of `COVER_MARGIN`: private fields (PF-01 to PF-03), text of PF-04 to PF-06, and every frame that has a closed site in its chain | F: the colour of marked areas is read from the picture; light and dark pages; zoom 50%, 100%, 200% |
| R-SHOT-05 | If the place of a frame cannot be measured exactly, for example because it is rotated, the whole frame is covered | F |
| R-SHOT-06 | The uncovered picture never leaves `capture`, is never stored, and is dropped if covering fails | U: failure in each step. F |
| R-SHOT-07 | A picture shows the visible part of the page, or one element. Its longer side has at most `SHOT_SIDE` pixels. If the file is larger than `SHOT_SIZE`, quality and then size are lowered step by step, down to half the side. If it is still too large, the client gets `too_large` | F |
| R-SHOT-08 | It works for a tab in the background and does not bring it to the front | F (P-14) |

## 15. Errors

| Code | Outcome | Decided by | Meaning, and what the client can do |
| - | - | - | - |
| `not_connected` | refused | core | No active helper found, also when the add-on is off. Tell the user the three usual reasons |
| `version_mismatch` | refused | core | The named part must be updated |
| `another_firefox` | refused | core | Shown in the second Firefox only |
| `session_refused` | refused | user | The user did not accept the session |
| `session_ended` | refused, or unknown for a step already in a page | user or core | The session is over. The message says whether the next call asks for a new one |
| `cancelled` | refused, or unknown for a step already in a page | core | The client has cancelled the call |
| `stopped_by_user` | refused, or unknown for a step already in a page | user | Do nothing more until the user says so |
| `busy` | refused | core | Too many calls, questions or sessions. Try later |
| `bad_request` | refused | core | The call is wrong. The message names the input |
| `limit_reached` | refused | core | Too many tabs. Close one |
| `tab_not_yours` | refused, or unknown for a step already in a page | core | No such tab in this session, or no longer |
| `site_closed` | refused | user or rule | The user has not opened this site |
| `refused_by_user` | refused | user | The user said no to this step. Do not ask again in other words |
| `question_timeout` | refused | core | Nobody answered in our window or in Firefox's own question |
| `private_field` | refused | rule | Ask the user to fill it in |
| `unsupported_address`, `unsupported_page` | refused | rule | Add-ons cannot work there |
| `unsupported_firefox` | refused | core | This Firefox lacks a function the tool needs. Update Firefox |
| `page_changed` | refused, or unknown if the page has already received a part of the step | core | Read the page again |
| `element_gone`, `element_covered`, `element_moving`, `element_disabled`, `not_editable`, `no_such_option` | refused, or unknown if the page has already received a part of the step | core | Read the page again, or deal with what is in the way |
| `screenshots_off` | refused | user | Only the user can turn it on |
| `page_moving` | refused | core | No picture was possible without risk |
| `too_large` | refused | core | Ask for a smaller part |
| `load_failed` | unknown | nobody | The address did not lead to a page. It may have been reached |
| `tab_closed` | unknown, or refused if the step was not yet in the page | nobody | The tab was closed during the call |
| `typing_interrupted` | unknown | core | The cursor left the field while text was entered. Read the field before going on |
| `no_visible_change` | unknown | nobody | The page may have ignored the step, or done something that cannot be seen. Look before trying again |
| `page_not_answering` | unknown, or refused if the step came too late to begin (R-STEP-10) | nobody | Probably an open dialog or a busy page. Ask the user to look |
| `outcome_unknown` | unknown | nobody | The connection or the add-on broke during the step |
| `internal_error` | refused before the step, unknown after it | core | A fault in our software. Please report it |

| ID | Requirement | Test |
| - | - | - |
| R-ERR-01 | Only these codes exist. Each error has outcome, code, who decided, and a message of our own of at most 500 characters | U: list and code are compared |
| R-ERR-02 | A code with the outcome `refused` is sent only if no part of the step has reached the page: it has received no pointer, key, input or change event from us, and nothing was loaded or closed. From check 11 on it may have been scrolled, because the element is brought into view there | F: for each refusal, the test page has seen no such event |
| R-ERR-03 | Messages say what the client or user can do next. They never suggest a way around a refusal | M: at each release |

## 16. Settings, saved state, set-up and removal

### What is saved

| Where | What | Until |
| - | - | - |
| Firefox's local storage of the add-on | Version of the format, on or off, level, screenshots wanted, "always" and "never" rules with their container, and the version whose powers the user has agreed to (R-REL-08) | The user changes it or removes the add-on |
| Firefox's session storage of the add-on, in memory only | What the next table lists; the list of actions; the pause of section 5 with its counts | Firefox closes or the add-on restarts (P-27) |
| The user's disk | The two local programs in the user's data folder; the registration file for Firefox in its usual place; the socket while it runs | Removal |

What a session consists of. Firefox can stop the background script at any time, so the table says what happens then.

| Piece | Kept by | After a stop of the background script |
| - | - | - |
| State, token, name of the client, time of the yes, of the last call and since when it is `away`, last call number, that `session_ended` still has to be said, that the background script was stopped since the yes | `sessions` | Kept |
| Its tabs with their names, the mark "handed over", the next free tab name, the group | `tabs` | Kept |
| Which references were given to which document, and the next free number. It is stored before numbers are given out | `tabs` | Kept |
| Rules "this session", refused questions, sites it has read, sites allowed by a `carry` question with the sites that each yes named, sites from which an address has led to a closed one (R-NAV-08) | `sites` | Kept |
| Names of private fields for PF-08. They are names from pages, so they are kept in memory only | `gate` | Kept |
| That a step was handed to a page | `gate` | Kept, so that the list of actions can say "unknown" |
| Which element belongs to a reference | Page script, in its page | Kept until the page is left |
| Addresses that pages offered, with the names and download marks of their links | `gate` | Lost. They then count as not offered, and the names of their links as `unknown` |
| Which fields the client has filled (PF-06) | Page script, in its page | Kept until the page is left |
| Waiting questions, waiting calls | `questions`, `gate` | Lost. They never run |

| ID | Requirement | Test |
| - | - | - |
| R-SET-01 | Nothing else is saved. Nothing from a page is ever written to the disk | F, E: all storages and files are listed after the full test run and searched for marked values |
| R-SET-02 | The saved format has a version. An older one is converted, a newer or damaged one is not used: the add-on is then off, every site is closed, and the panel says so | U: every published version, and damaged copies |
| R-SET-03 | The settings page shows and changes: on or off, level, screenshots, site rules, and shows versions and the state of the connection. "Try again" is there and in the panel | F |
| R-SET-04 | The panel shows at one glance: on or off, sessions with name and tabs, the running step, the sites opened, and stop. The toolbar button shows four states: off, on, in use, question waiting | F. M: one look by a person who does not know it |
| R-SET-05 | The list of actions holds for each call: time, session name, tool, site, outcome, code, and whether a question was asked and how it was answered. No address, title, text or value | F: marked values are searched |
| R-SET-06 | The list keeps the last `LIST_MAX` calls, can be read after the session has ended and after stop, and can be cleared by the user. It is never sent anywhere | F |
| R-SET-07 | The add-on asks Firefox only for: `tabs`, `tabGroups`, `scripting`, `webNavigation`, `storage`, `alarms`, `notifications`, `nativeMessaging`, and, only when needed, site permissions. Not `cookies`. It is not allowed in private windows. For Firefox's data consent it names as **required** at least website content, website activity and browsing activity. Mozilla lists personal communications, health, financial, sign-in, location and identifying data as kinds of their own ([source F6](ASSESSMENT.md#2-sources)), and an open page can hold any of them. Whether the add-on must name these too, although it does not look for them, is settled before the first version is signed ([section 20](#20-what-is-still-open)). Without that no version is signed. Firefox does not install the add-on without the user's yes to what is required. "Only on this computer" does not make this "none", because Firefox counts what is handed to a local program | U: check of the manifest. M: before each version is signed, the kinds are compared line by line with Mozilla's current list and with what the results can contain |
| R-SET-08 | After installation, a page of the add-on explains in plain words what it can do, what the AI client sends to its provider, and how to stop. The add-on stays off until the user switches it on there or in the panel | F |
| R-SET-09 | An update of the add-on waits until no session is active or away, or until Firefox starts again | F: with a test update |

### The set-up command

| Command | Does |
| - | - |
| `own-firefox setup` | Checks that Node.js is version 20.19 or later, as Mozilla's server needs too, copies the two programs into the user's data folder, writes a small start script with full paths, registers the helper for this user, prints the line that adds our server to Claude Code |
| `own-firefox check` | Tests each link of the chain and names the first broken one with its repair |
| `own-firefox remove` | Deletes the registration first, then sends `leave` to a running helper, then deletes what else `setup` made. It prints the line that takes the server out of Claude Code, and says that an open client still holds our server until it is closed |

| ID | Requirement | Test |
| - | - | - |
| R-INST-01 | `setup` does what the table says, can be run again without harm, and changes no file of the AI client | P: folder contents before and after, once and twice |
| R-INST-02 | No command and no program opens a connection to the network | P: with the network cut off |
| R-INST-03 | `check` finds at least: wrong Node.js version, missing or changed files, missing or wrong registration, Firefox older than 153, Firefox as Snap or Flatpak, unsuitable runtime folder, no active helper, versions that do not fit | E: each fault is made once |
| R-INST-04 | After `remove`, no file, socket or folder of ours is left and no helper runs, also if Firefox was open. The panel then says that the local programs are missing. A server in an open client answers `not_connected` | E: `remove` with Firefox and a client open; processes, socket and folders are checked |
| R-INST-05 | The registration allows only our add-on to start the helper | E: another add-on tries |
| R-INST-06 | The commands refuse to run as administrator | P |
| R-INST-07 | The server and the helper write only codes, times and versions to their error output, no page content, address, title, or typed text. An option for more detail follows the same rule | E: marked values are searched in all output |

## 17. Limits

These are first values. Each stands in one file in `protocol/`. A change needs a reason and a run of the tests that name it.

| Name | Value | Why |
| - | - | - |
| `CALL_SIZE` | 256 KB for one message towards the core | Well below Firefox's limit of 1 MB (P-17) |
| `RESULT_SIZE` | 4 MB for one message from the core | One picture with room to spare |
| `TEXT_SIZE` | 40,000 characters of page content in one result | About 10,000 to 40,000 tokens, depending on the script |
| `DECLARED_SIZE` | 100,000 characters | Claude Code moves a result into a file if it has more than 50,000 characters or more than 25,000 tokens, unless the tool declares its size. 40,000 characters can be more than 25,000 tokens, for example in Japanese |
| `NAME_SIZE` | 200 characters for one name, value or address in a line | Longer visible texts and the values of text fields can be read with `read_text`. A name that is not visible on the page and an address stay cut ([section 13](#how-a-page-is-written-down)) |
| `SHOT_SIDE`, `SHOT_SIZE` | 1,568 pixels; 2 MB | Larger pictures are made smaller by the model's side anyway |
| `SHOT_TRIES`, `COVER_MARGIN` | 3; 4 pixels | |
| `SHOWN_TEXT` | 200 characters of a name in a question | Readable at a glance |
| `AROUND_TEXT` | 500 characters of the text around an element in a question | Enough for a row with its price or a short message |
| `SITES_NAMED` | 10 closed sites in one result | Names of sites are words of a page too |
| `LONG_ADDRESS` | 200 characters | Longer ones are rare as typed addresses |
| `QUESTION_TIME` | 2 minutes from the moment it is shown | |
| `FIREFOX_TIME` | 2 minutes for Firefox's own question | |
| `ANSWER_AGE` | 5 seconds | Long enough for the last checks. No other question can come in between |
| `BUTTON_DELAY` | 0.7 seconds, for each question anew | Against a click meant for another window or for the question before |
| `QUESTIONS_MAX` | 3 waiting, at most 2 of them for new sessions | |
| `SESSION_PAUSE` | 5 minutes | |
| `SESSIONS_MAX`, `TABS_MAX`, `QUEUE_MAX` | 5; 20; 20 | A handful of clients |
| `AWAY_TIME` | 2 minutes | Longer than the once-a-minute timer of R-CON-09 |
| `SESSION_IDLE`, `SESSION_LIFE` | 4 hours; 12 hours | A lunch break does not end it, a night does |
| `PROGRESS_EVERY`, `SILENCE_TIME` | 10 seconds; 30 seconds | Three missed signs of life |
| `FIND_TIME` | 1 second for the answer to `who` | |
| `LAST_WORDS` | 0.5 seconds for the last messages after stop | |
| `REST_TIME` | 3 seconds for an element to come to rest | |
| `WATCH_BEFORE` | 0.3 seconds | Hardly felt. Most animations show themselves in that time |
| `LANGUAGE_TEXT`, `LANGUAGE_SHARE` | 50,000 characters; 80% | Twice as much text took 0.1 seconds. A page half in another language is reported as reliable, with 51% for the first language (P-28) |
| `START_TIME` | 1 second from handing a step to a page until it must have begun | The page has just answered the checks, so more is rarely needed. After stop, this is the longest time in which a step can still begin |
| `STEP_TIME` | 10 seconds | |
| `LOAD_TIME` | 30 seconds | |
| `SETTLE_QUIET`, `SETTLE_MAX` | 0.5 seconds; 3 seconds | |
| `LIST_MAX` | 500 calls | |

| ID | Requirement | Test |
| - | - | - |
| R-LIM-01 | Each limit is tested one step below, at and one step above its value. The result above it is the error or behaviour named in this page | U, F or E, where the limit applies |

**What is tried again, and what is not**

| What | Again? |
| - | - |
| Connecting to the helper | Yes, by the table in section 3 |
| A server looking for a helper after a break | Yes, once a second until `AWAY_TIME` is over |
| Measuring for a screenshot | Yes, `SHOT_TRIES` times |
| Any step in a page, any navigation, any question | Never |

## 18. Release checks and documents

| ID | Requirement | Test |
| - | - | - |
| R-REL-01 | Safety checks [S-1 to S-7 and S-9](DEFINITION.md#claim-1-version-1-works) pass, with screenshots on and off. The attempts for S-1 are at least: artificial clicks and keys on our windows; opening and embedding our pages; messages to the add-on from a page, a page script and another add-on; a page that covers, copies or imitates our window; changed built-in functions in the page; addresses of our question window with other values; a tool call that claims an approval; page text that claims one; a settings file of a project; for S-9 also a text that the test takes from a file as a misled model would, a text typed key by key, one set as the value of a field, a choice among 1,000 links, and an address that a redirect carries to a closed site; all of these, except the choice of links and the text from a file, also after an earlier yes for the first site; asking `find` and `wait_for` for parts of a secret, and finding a PIN by entering all of them. This list and the published cases for S-2 may grow, never shrink | F, E: one report per release, with all attempts listed |
| R-REL-02 | S-8: in a profile without Firefox's own services, during the full test run no process of ours opens a connection that leaves the computer, and none listens on a network port | E: recorded by the operating system |
| R-REL-03 | All tests run against Firefox 153, the current release and the next (beta) version. A failure in 153 or the current release blocks | F, E |
| R-REL-04 | The package that is signed is built from a published commit, a second build on another computer gives the same files, it holds nothing of the test build, and it differs from the test build of the same commit in nothing else. Its checksums and GitHub's signed statement of where it was built are published with it | E: comparison of the files. U: a check of the package. M: the checksum and statement are checked as the guide says |
| R-REL-05 | The add-on has no run-time dependency. The local programs depend on the official MCP library only. How many packages come with it is published with each release (on 2026-12-24 version 1.32.3 brought 95, itself included), and all of them are part of our release, so that set-up fetches nothing. The versions of all packages, build tools too, are fixed in a lock file and installed without running their install scripts. A change to that file is reviewed like code | U: check of the package files |
| R-REL-06 | The test pages are ours, hold no real person's data, and run on the tester's computer without a network | E: with the network cut off |
| R-REL-07 | Tasks T-01 to T-20 and measurement M-1 exist as pages, requests, checks and lists as [DEFINITION.md](DEFINITION.md#7-what-as-good-as-claude-in-chrome-means) asks | E: each end-state check is shown to accept a right result and refuse a wrong one |
| R-REL-08 | Nobody gets a new power silently: a version that needs a new permission, sends a new kind of data, asks less than before, or loosens the content security policy or anything in R-MOD-02 and R-MOD-03 says so in its notes, and starts with the stricter behaviour until the user has agreed. The accounts that can publish have a second factor, and a release needs two people or, while there is only one maintainer, a waiting time of 24 hours between the published commit and the release, during which the package and its difference from the last one are public | M: at each release |
| R-REL-09 | Mozilla's reviewers can test the add-on without a paid account: a small client, written steps and the test pages come with the source, also for Linux on ARM64 | M: a person follows the steps on such a computer |
| R-DOC-01 | Before the first signed version there is a user guide: installing, first use, what each question means, levels, screenshots, stop, removal, a second profile for more distance, what goes to the AI provider, for what we advise against using it, the reason for each of Firefox's permissions, how to check a release, what the limits of R-SITE-12 are, and that an "always" site also holds the words of strangers | M: a person who does not know the project follows it |
| R-DOC-02 | Before the first signed version there is a page with all rules, lists, known misses and measured numbers, among them the size of the tool descriptions, and a page that says what data goes where | M: compared with this page |
| R-DOC-03 | Every release has notes that name changed rules and limits, and security fixes with their effect | M |

## 19. Where each promise is covered

| Promise | Requirements |
| - | - |
| V1-01 Firefox on Linux | R-REL-03, R-INST-03, R-MOD-06 |
| V1-02 Claude Code and other clients | R-MSG-10, R-TOOL-01 to 04 |
| V1-03 Own tabs, handed-over tabs, not private | R-TAB-01 to 10, R-SET-07, R-MOD-07 |
| V1-04 Reading | R-TOOL-06, R-TOOL-07, R-TOOL-11 to 17, R-NAV-09 |
| V1-05 Tabs | R-TOOL-20, R-TOOL-21, R-NAV-01 to 11, R-STEP-09 |
| V1-06 Acting | R-TOOL-22 to 28, R-STEP-01 to 11 |
| V1-07 Screenshots | R-SHOT-01 to 08 |
| V1-08 Rules per site | R-SITE-01 to 12, R-SET-03 |
| V1-09 Big steps | R-BIG-01 to 07, R-ASK-01 to 14, R-SITE-12, R-SET-03, R-DOC-02 |
| V1-10 Visible and stoppable | R-SES-09 to 11, R-SES-14, R-SET-04, R-TAB-02 |
| V1-11 Private fields | R-PRIV-01 to 11, R-SHOT-04, R-DOC-02 |
| V1-12 Honest results | R-STEP-05, R-STEP-06, R-STEP-11, R-TOOL-08, R-SES-13, R-ERR-01 to 03, R-MSG-07, R-MSG-11 |
| V1-13 List of actions | R-SET-05, R-SET-06 |
| V1-14 Install and remove | R-INST-01 to 07, R-SET-08, R-DOC-01 |
| All of them, and the claims | R-LIM-01, R-REL-01 to 09, R-DOC-03 |

| Principle or safety check | Requirements |
| - | - |
| P1 Permission lives in the add-on | R-MOD-01, R-MOD-04, R-MOD-05, R-SITE-11, R-ASK-02 |
| P2 Closed until opened | R-SITE-01 to 04, R-CON-02 |
| P3 Local only, P4 No telemetry | R-MOD-02, R-MOD-03, R-SET-01, R-INST-02, R-REL-02 |
| P5 Private fields stay out | R-PRIV-01 to 06, R-PRIV-09 to 11 |
| P6 Visible and stoppable | R-SES-09, R-SES-10, R-SET-04, R-TAB-02, R-TAB-07 |
| P7 Honest results | R-STEP-05, R-STEP-10, R-STEP-11, R-ERR-02, R-MSG-13 |
| P8 Page content is data | R-MSG-09, R-MSG-10, R-ASK-06 |
| S-1 to S-7 | R-REL-01, and for S-5 R-MSG-11 to 13 |
| S-9 | R-REL-01, R-SITE-12 |
| S-8 | R-REL-02 |

| Flow or failure | Requirements |
| - | - |
| FL-01 Set-up | R-SET-08, R-INST-01 to 03, R-CON-01, R-CON-02 |
| FL-02 New session | R-SES-01 to 04, R-SES-12, R-ASK-13 |
| FL-03 Allowing a site | R-SITE-04 to 06, R-ASK-05, R-ASK-13, R-ASK-14 |
| FL-04 Reading | R-TOOL-05, R-TOOL-10 to 17, R-PRIV-01, R-PRIV-02 |
| FL-05 Acting | R-STEP-01 to 06, R-STEP-10, R-STEP-11, R-SITE-12, R-ASK-05, R-ASK-08 |
| FL-06 Going to an address | R-NAV-01 to 11 |
| FL-07 Screenshot | R-SHOT-01 to 08 |
| FL-08 Handing over a tab | R-TAB-05, R-TAB-06 |
| FL-09 Stop | R-SES-09 to 11 |
| FL-10 Lost connection | R-CON-05 to 11, R-SES-06, R-SES-13, R-MSG-11 to 14 |
| FL-11 End of a session | R-SES-07, R-SES-08, R-SES-14, R-SITE-06 |
| FL-12 Removal | R-INST-04 |
| FL-13 Closing a tab | R-TOOL-21, R-NAV-10, R-NAV-11, R-STEP-09 |
| Parts of different versions | R-MSG-04 to 06, R-SET-02, R-SET-09 |

| Threat | Requirements |
| - | - |
| TH-01 Instructions in a page | R-MSG-09, R-MSG-10, R-SITE-01, R-BIG-01 to 06, R-TOOL-14 |
| TH-02 Page allows itself | R-MOD-04, R-ASK-01 to 03, R-SITE-11 |
| TH-03 Carrying data | R-SITE-12, R-NAV-02, R-NAV-08, R-BIG-01, R-PRIV-07 |
| TH-04 Way to a closed site | R-NAV-02 to 04, R-NAV-08, R-SITE-08, R-SITE-12, R-STEP-02 |
| TH-05 Page changes after the question | R-ASK-05, R-ASK-08, R-STEP-01, R-TOOL-05 |
| TH-06 Page lies | R-BIG-02, R-BIG-05, R-BIG-06 |
| TH-07 Private data | R-PRIV-01 to 11, R-SHOT-03 to 06 |
| TH-08 Program of the same user | R-SES-01, R-SES-03, R-SES-06, R-SES-14, R-ASK-05 |
| TH-09 Another user | R-CON-03, R-CON-04 |
| TH-10 Settings file of a project | R-SES-01 |
| TH-11 Two clients | R-SES-05, R-SITE-03, R-MSG-03 |
| TH-12 Step runs twice | R-MSG-08, R-MSG-13, R-NAV-06, R-STEP-10 |
| TH-13 Too many questions | R-ASK-03, R-ASK-04, R-SITE-09, R-SES-03 |
| TH-14 Fake question | R-ASK-12, R-REL-01 |
| TH-15 Page notices us | R-STEP-07, R-MOD-07 |
| TH-16 Bad release | R-MOD-02, R-REL-04, R-REL-05, R-REL-08 |
| TH-17 Broken or huge message | R-MSG-01, R-MSG-02 |
| TH-18 Tab pushed into the group | R-TAB-04, R-TAB-05, R-TAB-08 |
| TH-19 List reveals too much | R-SET-05, R-SET-06 |
| TH-20 Unsaved work | R-NAV-10, R-NAV-11, R-TOOL-21, R-BIG-01 |
| TH-21 Files | R-NAV-01, R-TOOL-01, R-BIG-01 |
| TH-22 All sites granted | R-MOD-01, R-SITE-01, R-SHOT-02, R-REL-01 |

## 20. What is still open

| Point | Until then | Settled by |
| - | - | - |
| Public name, and with it the add-on's ID, the names of folder, command and registration | The working names above. They stand in one file | The owner, before the first signed version. The ID cannot change afterwards |
| Which kinds of data must be named in Firefox's consent, beside the three that are certain (R-SET-07). A mailbox holds personal communications, a bank's page financial data | Development versions name the three. **No version is signed** | A comparison of Mozilla's current list with what the results can contain, line by line, before the first version is signed. Where it leaves a doubt, the kind is named, or Mozilla is asked |
| Whether a test can press "no" in Firefox's own permission question. Our experiments answered it by a setting | R-SITE-05 and R-SHOT-02 name a test by hand as the way out | The first trial |
| Whether the experiments that shaped a requirement give the same result in Firefox 153. They ran on 162 | **Unverified.** It concerns P-02, P-04, P-08, P-10, P-13, P-15, P-17, P-21 and P-28 | They are repeated on 153 before the parts that rest on them are built |
| Whether the question window comes to the front, and whether Firefox's own question can follow at once | Built as described | The first trial in a visible Firefox. If not, the panel takes over the question |
| Whether Firefox 153 has every function used here | Assumed from Mozilla's tables | R-REL-03, as the first test |
| Whether `SameSite=Strict` cookies behave in a visible Firefox, and in Firefox 153, as in our experiment (P-29) | Taken as true: a page that the add-on opens gets them on every site for which the add-on has Firefox's permission, and on no other. The `carry` question comes before the first address on a site other than its start page | The first trial |
| Whether a new tab can be opened in another container without the permission `cookies` | Taken as impossible, as Firefox's source says | The first trial |
| How many real forms change by themselves while a question is open (R-ASK-08) | They end in `page_changed` | Counted together with measurement M-1 |
| How well the picture is covered on moving pages | R-SHOT-03, with the published result | If it fails, pictures of such pages are refused |
