---
layout: talk
---

# Like It or Not, You're the CTO Now

**Conference:** AI Agents Seattle, December 2026
**Date:** 2026-12-15
**Slides:** [View slides (59-page PDF)](https://drive.google.com/file/d/10LUtEo468YfDs_XIQ0M-GVTxo9Nkgt7G/preview)
**Video:** [View Video](https://youtu.be/TaKnzmhtHgs)

A presentation at AI Agents Seattle (Foundations) in
                    December 2026 in
                    Seattle, USA by
                    {{ site.speaker.display_name | default: site.speaker.name }}

## Abstract

Ever had your CTO appear at your desk and ask about the one decision you weren't sure of all month? How the hell did they know to ask about that? You're going to need that ability, because now you have developers reporting to you whether you want it or not: AI coding agents. You built a nice agentic workflow: your agents write the code and review each other's work. Next, you give them an architect, a tester and a team lead, and you can have a whole software factory running while you do something else, and you go "oh my god". And then you look at what it shipped and ask, "What is this crap?" Annoyingly, the AI reviewers approved all of it. In this talk, Baruch shows both how you build your software factory and how you run it. Which engineering leadership skills apply directly to AI context management, and how can you gain the uncanny omnipresence of a true CTO, asking your agents the right questions at the right time?

## Resources

### The map from slide 54

I said it's in the shownotes. Here it is, full size: Port's Software Factory Market Map. Yes, Port drew it. Yes, Port is on it. Several times.

[![The Software Factory Market Map](/assets/images/ai-agents-seattle-2026-cto-now-market-map.png)](/assets/images/ai-agents-seattle-2026-cto-now-market-map.png)

- [Zohar Einy: The market is now called software factory. So I mapped it again.](https://newsletter.port.io/p/the-market-is-now-called-software)

### Orders for Monday, 0900 · slides 49 and 50

- [Order one: move the rule out of prose and into a check that fails (Claude Code hooks)](https://code.claude.com/docs/en/hooks)
- [Order two: an outsider reviewer from a second model family (Codex reviews on GitHub)](https://learn.chatgpt.com/docs/third-party/github)
- [The test merit bar: if this test were deleted, could a real, plausible bug ship undetected?](https://github.com/jbaruch/coding-policy/blob/main/skills/coding-contracts/references/testing-standards.md#merit)
- [jbaruch/coding-policy: how agents write code around here, written down as a policy](https://github.com/jbaruch/coding-policy)
- [context.supply: a package manager for coding agents' skills, hooks and rules](https://context.supply/)

### Who examines the product? · slide 51

- [Jev: the jev skill in coding-policy, the classifier that rings the bell](https://github.com/jbaruch/coding-policy/tree/main/skills/jev)
- [TypeSafe Choice: the System One question type behind Jev](https://docs.typesafe.ai/primitives/choice)

### Here's what you're missing · slide 53

We build one at Port. Other platforms are available.

- [Port: the AI software factory platform](https://www.port.io/)
- [Context Lake: who owns what, and what breaks if an agent touches it](https://www.port.io/platform/context-lake)
- [Context Lake docs](https://docs.port.io/context-lake/overview/)
- [Hannah Rifkin, "You can see everything (but it might cost you)": the other talk that night](https://luma.com/7lmkqvyh)
- [Factory Lines: governed workflows for every kind of work](https://www.port.io/blog/announcing-factory-lines-in-port)
- [Human-Agent Collaboration: which actions need a human, by risk and policy](https://www.port.io/platform/human-agent-collaboration)
- [Virtual MCP servers: exactly the tools each agent's job needs](https://docs.port.io/agent-management/virtual-mcp-servers/)
- [Port AI Skills: one skills registry for the whole company](https://docs.port.io/agent-management/skills/overview/)
- [Governance: every agent, tool and action across the SDLC](https://www.port.io/platform/governance)
- [Metrics and AI ROI: is any of it worth what it costs?](https://www.port.io/platform/metrics)

### The factories

- [Herdr: what factory one ran on](https://herdr.dev/)
- [herdrdev/herdr: the original Herdr TUI](https://github.com/herdrdev/herdr)
- [jbaruch/herdr-policy: factory one's team coordination policy](https://github.com/jbaruch/herdr-policy)
- [jbaruch/software-factory: factory three, the 46-line skill growing back under a flashlight](https://github.com/jbaruch/software-factory)
- [Rex: the terminal platform that took over the runtime's job](https://www.superlogical.com/rex)
- [jbaruch/agentic-context-registry: the registry behind context.supply, whose tests outgrew the product](https://github.com/jbaruch/agentic-context-registry)
- [Agent Skills: the open format behind skills that load when relevant](https://agentskills.io/home)

### Receipts: the PRs and issues behind the stories

- [The ctrl+c that killed a worker mid-task (coding-policy e16b8259) · slides 18, 24](https://github.com/jbaruch/coding-policy/commit/e16b8259)
- ["Say go and I'll merge as soon as it's green" (coding-policy #187) · slides 19, 41](https://github.com/jbaruch/coding-policy/issues/187)
- [A hundred thousand lines of policy (coding-policy PR #769) · slide 25](https://github.com/jbaruch/coding-policy/pull/769)
- [The test binary that took a 64 GB Mac mini out of memory (agentic-context-registry #399) · slides 27, 28](https://github.com/jbaruch/agentic-context-registry/issues/399)
- [The 133 GB build cache (software-factory #183) · slide 29](https://github.com/jbaruch/software-factory/issues/183)
- [One full test suite at a time, after the Mac mini ran out of memory again (software-factory PR #352) · slide 29](https://github.com/jbaruch/software-factory/pull/352)
- [Why aren't the lines busy? (software-factory PR #103) · slides 30, 43](https://github.com/jbaruch/software-factory/pull/103)
- [The two-tab incident (software-factory #266) · slides 31, 44](https://github.com/jbaruch/software-factory/issues/266)
- [The rule it produced: judge simplicity against the stated goal (coding-policy PR #899)](https://github.com/jbaruch/coding-policy/pull/899)
- [217 orphaned processes, the reaper, and a reviewer that ran nothing (software-factory PR #348) · slides 29, 39, 45](https://github.com/jbaruch/software-factory/pull/348)
- [52,697 lines deleted, a 46-line skill left (software-factory PR #308) · slide 36](https://github.com/jbaruch/software-factory/pull/308)
- [Delete the census (agentic-context-registry PR #410) · slide 38](https://github.com/jbaruch/agentic-context-registry/pull/410)
- [The merit bar becomes policy (coding-policy PR #960) · slide 38](https://github.com/jbaruch/coding-policy/pull/960)
- [The exit file instead of the status light (software-factory PR #342) · slide 39](https://github.com/jbaruch/software-factory/pull/342)
- [Briefs as files (software-factory PR #344) · slide 39](https://github.com/jbaruch/software-factory/pull/344)
- [Insider review becomes mandatory (software-factory PR #341) · slide 39](https://github.com/jbaruch/software-factory/pull/341)

### Further reading

- [Engineering Context So AI Stops Guessing (BaselOne 2026): the previous version of this talk](https://speaking.jbaru.ch/talks/baselone-2026-context/)
- [Engineering Context So AI Stops Guessing: the BaselOne recording](https://www.youtube.com/watch?v=c-NNUqZLbAo)
- [How to Design Context for Your AI Software Factory (Port blog)](https://www.port.io/blog/design-context-ai-software-factory)
- [How to Manage Agents and Skills in a Software Factory (Port blog)](https://www.port.io/blog/manage-ai-agents-skills-software-factory)
- [StrongDM Software Factory: the original dark factory](https://factory.strongdm.ai/)
- [Simon Willison: how StrongDM's AI team build serious software without even looking at the code](https://simonwillison.net/2026/Feb/7/software-factory/)
- [OpenAI: Harness engineering, leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [jbaruch/speaker-toolkit: how this deck was made](https://github.com/jbaruch/speaker-toolkit)
