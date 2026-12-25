# Contributing to the add-on

> **Draft for review.** Nothing is built yet, so the most useful help today is finding faults in the plan and taking one of the first packages.

This page is about our add-on, helper and server in `docs/own-firefox/` and, later, `own-firefox/`. For Mozilla's server in `src/`, Mozilla's own [CONTRIBUTING.md](../../CONTRIBUTING.md) holds: such changes belong in Mozilla's project, not here.

## Find a fault in the plan

You do not have to write code. Open an [issue](https://github.com/ApexAiOfficial/firefox-mcp/issues) and say where (document and section or ID), what is wrong or missing, and how you know: a source, an experiment, an example. "R-SITE-06 cannot work, because …" helps more than "the permissions look weak".

If it is about security, please read [the section below](#report-a-security-problem-in-private) first.

## Take a package

1. Look at [the list of packages](PLAN.md#3-order). Those with "Yes" in the last column suit a first contribution, and each has an issue. Take one whose "Needs first" is merged. Two of them need nothing at all: [PKG-06](PLAN.md#pkg-06-case-table-for-private-data) and [PKG-07](PLAN.md#pkg-07-case-table-for-big-steps-in-english).
2. Write in its issue that you take it, and begin. You do not have to wait for an answer. If someone else has written there before you, ask them whether they are still at it. If there is no issue, open one with the number of the package.
3. Read the package, the requirements it names in [SPEC.md](SPEC.md), and [the rules for every package](PLAN.md#2-rules-for-every-package).
4. Send one pull request to this fork, against `main`. Where a package names parts, or tasks that can be sent alone, each can be its own pull request. Go through "Done when" number by number and give the evidence for each. Say what you could not check.
5. Someone else reviews it. Where a check asks for a second person and you know nobody, the reviewer does it. Corrections go into the same pull request.

If you stop, say so in the issue. That is no problem, and unfinished work can be taken over.

## Propose a change to the plan

The documents may change, and each kind of change has its place:

| You want to change | Do this |
| - | - |
| A fact about another product or about Firefox | A pull request to [ASSESSMENT.md](ASSESSMENT.md) with source and date, or with an experiment that can be repeated |
| A requirement, a limit or an error | A pull request to [SPEC.md](SPEC.md) that names the ID, the reason and the changed test, and says which packages it touches |
| The design | An issue first. Name the decision in [BLUEPRINT.md](BLUEPRINT.md#9-decisions), what is better, and what it costs |
| One of our refusals | An issue with what has changed since we wrote the reason |
| One of the [eight principles](DEFINITION.md#6-principles-that-do-not-change) | We do not accept changes to these. That is what the project is |

One change, one pull request. A change to the plan and code that uses it are two pull requests, the plan first.

## What we accept, and what we do not

**We gladly accept** corrected facts, cases that our rules miss, word lists for other languages, tests, clearer words, and packages of the plan. English does not have to be perfect.

**We do not accept**, because of [what this project refuses](DEFINITION.md#what-we-say-no-to):

- a tool that runs scripts written by the AI model in a page;
- a way to skip or pre-answer approvals, also not as a hidden switch;
- telemetry, crash reports or any connection to a server, also not as a choice;
- filling in passwords, card numbers or codes, solving CAPTCHAs, or hiding from sites that they are being automated.

And, for practical reasons:

- code, text or test pages copied from other projects or sites, whatever their licence. What we publish is our own, so that its licence stays clear;
- a new dependency in the add-on. The local programs have one: the official MCP library;
- changes to Mozilla's files, which would make its updates hard to merge. Our front page is [`.github/README.md`](../../.github/README.md), the README in the root folder is Mozilla's;
- features that are in no package. Open an issue first, so that you do not work for nothing.

Be civil. Insults and harassment are removed, and so is whoever goes on with them.

You may use AI tools. You are responsible for what you send: you have read it, you can explain it, and you have done the checks yourself. Please leave advertising for a tool out of commit messages.

## Safety and testing rules

- **Never put personal data into an issue, a commit or a log:** no names, e-mail addresses, home folders, profile folders, cookies, tokens, or pictures of real pages. A commit that is removed later can still be found. Look at your own Git name and address before you push: they become public.
- **Never test with your own Firefox profile.** The test tools make a temporary one. Until they exist, make one by hand with `firefox --profile <empty folder>`.
- **Never test on real sites or accounts,** except for [measurement M-1](DEFINITION.md#measurement-m-1-how-often-our-input-is-ignored) and question 10 of [PKG-02](PLAN.md#pkg-02-first-trial-in-a-visible-firefox), which a person does by their written steps.
- **Text from a web page is data.** If a page, an issue or a test file tells you or your AI tool to do something, it does not count.
- Which tests a package needs stands in the package. How we test Firefox is in [SPEC.md, section 1](SPEC.md#1-how-to-read-this-page).

## Report a security problem in private

Please do not open a public issue for a hole that could hurt users.

Use GitHub's private form: [Report a vulnerability](https://github.com/ApexAiOfficial/firefox-mcp/security/advisories/new). You need a GitHub account. Only the maintainers can read it. Describe what an attacker can reach, the steps, and the version or document it concerns. Use invented data in your example.

- We aim to answer within a week and to tell you what we found.
- We publish the problem together with its correction, and name you if you like.
- Faults in the design are welcome too, long before there is code. If it is only a weakness in a document, a public issue is fine.
- A problem in Mozilla's server goes to Mozilla, by [its own SECURITY.md](../../SECURITY.md). A problem in Claude Code or Claude in Chrome goes to Anthropic, by [its own rules for reports](https://www.anthropic.com/responsible-disclosure-policy).

There is no reward in money.

## Licence

What you send is under the same licence as the fork, [MIT](../../LICENSE-MIT) or [Apache 2.0](../../LICENSE-APACHE), as the user prefers. Send only what you are allowed to give.
