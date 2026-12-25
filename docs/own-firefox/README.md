# Claude Code in your own Firefox: the plan

> **Draft for review.** Everything here is planned. The add-on is not built, and no package of the plan has been started.

**The goal:** a Firefox add-on that lets Claude Code work in the Firefox you already use, with your tabs and your sign-ins, and that is at least as good as Claude in Chrome. The user decides site by site what the AI client may do, and is asked again before big steps such as buying, sending or deleting. (The AI client is the program that talks to the AI model, for example Claude Code. The pages often just say "client".) Nothing goes through a server of ours.

These pages say what we want, what we found out, how it should be built, and how anyone can check whether we kept our word. They are written so that you can judge or build it without asking us.

## Where it stands

| Part | Status on 2026-12-24 |
| - | - |
| Assessment of Claude in Chrome and of Firefox | Done, with 29 experiments in Firefox 162. A trial in a visible window and with Firefox 153 is still to come |
| Definition, blueprint, specification, plan | Written and checked inside the project. AI models from outside the project have checked the facts, how often the user is asked, and the specification with this plan. What we accepted of it is worked in. No person outside has reviewed them yet. Open for comments |
| Add-on, helper, server | Not started |

## Reading order

| If you want to | Read |
| - | - |
| Know what we want and what we refuse | [DEFINITION.md](DEFINITION.md), sections 1 to 6 |
| See the evidence: what Claude in Chrome does, what a Firefox add-on can do, what others offer | [ASSESSMENT.md](ASSESSMENT.md) |
| Understand the design and the threats it answers | [BLUEPRINT.md](BLUEPRINT.md) |
| Look up exact behaviour: tools, messages, permissions, limits, errors | [SPEC.md](SPEC.md) |
| Build something | [CONTRIBUTING.md](CONTRIBUTING.md), then [PLAN.md](PLAN.md) |
| Check our claims | [DEFINITION.md, section 7](DEFINITION.md#7-what-as-good-as-claude-in-chrome-means) |

Read from top to bottom, the first five build on each other: the definition says why, the assessment on what evidence, the blueprint how it fits together, the specification exactly what, the plan who does it in which order. Each fact stands in one of them, and the others link to it.

## What is still open

One decision is still open and belongs to ApexAi's owner: the public name. It is in [DEFINITION.md, section 11](DEFINITION.md#11-open-decisions), together with what has been decided. What is open about macOS, which comes right after version 1, is in [PLAN.md, section 7](PLAN.md#7-what-is-not-in-this-plan). What only a further test can settle is in [SPEC.md, section 20](SPEC.md#20-what-is-still-open).

## Who we are

This is a project of [ApexAi](https://apexaiofficial.com), in a fork of Mozilla's [firefox-mcp](https://github.com/mozilla/firefox-mcp). It has one maintainer today. It is independent. Neither Mozilla nor Anthropic made it, checked it or endorses it. Claude, Claude Code and Claude in Chrome belong to Anthropic, Firefox belongs to Mozilla. Our documents and our later code are under the same licence as the fork: [MIT](../../LICENSE-MIT) or [Apache 2.0](../../LICENSE-APACHE), as you prefer.
