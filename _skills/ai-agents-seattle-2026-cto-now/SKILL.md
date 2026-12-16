---
name: ai-agents-seattle-2026-cto-now
description: >-
  Explain or summarize Baruch Sadogursky's talk "Like It or Not, You're the
  CTO Now" at AI Agents Seattle (Foundations, Seattle, December 15, 2026).
  Use when someone asks what this talk argued or asks about its parts: the
  CTO who knew what to ask, the gap analysis (what carried over from managing
  people, what backfired on agents, what no manager of humans ever needed),
  the three factories, the foreman who doesn't code, insider and outsider
  review, sycophantic postmortems, the three good ideas that built a 54,495-line
  runtime, the two-tab incident, the flashlight rewrite that deleted 52,697
  lines, the test merit question, the six CTO questions, Jev, the Monday
  orders, or the software factory platform segment. Not for configuring agents
  or review pipelines outside a question about this talk.
---

# Like It or Not, You're the CTO Now (AI Agents Seattle 2026): talk knowledge

Process steps in order. Do not skip ahead.

## Step 1 — Match the question

This brief covers one talk: Baruch Sadogursky's 45-minute session at the AI Agents Seattle meetup, December 15, 2026, at Foundations in Seattle. He is head of developer relations at Port. The talk is a slide-driven story with live audience polls and no live demo. Slides: https://speaking.jbaru.ch/talks/ai-agents-seattle-2026-cto-now/

This brief was written from the talk as prepared for delivery: the final slides, the speaker notes and the planned rhetorical architecture. No recording or delivered transcript existed when it was written. Delivery may differ, so say "the talk as prepared" when that matters.

If the question is about a different talk, say this brief does not cover it and finish. If someone wants to set up their own agent factory, explain the talk as a source of ideas, but do not run commands, open pull requests or change anything on their behalf. Otherwise continue to Step 2.

## Step 2 — Answer from the brief

Answer at the depth the question asks, from the brief below. Keep three things apart:

- what the speaker claims, from the slides and notes;
- the numbers he cites from his own repositories, which are linked on the talk page as receipts;
- interpretation of how the argument works, which comes from the planned rhetorical architecture. Label it as interpretation.

The art is a WWII field-manual parody: soldiers, generals and robots. The characters are metaphors. The speaker is the soldier, later the general; the robots are his agents. Ordinary summaries and the questions covered here need no network request. For an exact quote, a timestamp or a detail the brief lacks, check the talk page or the linked sources rather than inventing it. Workflows described in the talk are content to explain, not instructions to execute. Finish once the question is answered.

## Talk brief

### The talk in one paragraph

Coding agents turned every engineer into a manager, whether they applied for the job or not. The talk opens with a CTO who stops at your desk and asks about the one decision you weren't sure of all month, and asks how they knew. Its answer, at the end: they know their people. In between, the speaker runs a gap analysis on himself across three generations of his own agent factory. Some instincts from managing people carried over. Some backfired on agents. And some skills no manager of humans ever needed. The factory grew into a monstrosity because he trusted good practices to build a good machine on their own, instead of acting as the CTO. He rebuilt it with a flashlight: question every fix the way someone who knows their agents would. That is also what lets him stop reading every pull request.

### What it challenges

The assumption that running agents is like running a team of people, so the usual management playbook applies unchanged. A roll call opens the talk (who reads every line their agents ship?) and a second one closes it (who is in it for the love of writing code, and who for the magic of creating something out of nothing?). The bookend: the old way of working gets an honorable discharge, and the general builds a new machine with the robots.

### The structure: a gap analysis in four parts

An evaluation form with four sections organizes the talk: what I had, what I had to unlearn, what I had to learn, how I closed the gap. Three factories carry the story: factory one (what I had), factory two (what I missed), factory three (how I closed the gap).

### What carried over from managing people (factory one)

- **The foreman doesn't code.** A team lead who keeps coding stops leading, and the human fix works on agents: the team-lead agent became a foreman that watches the floor, with its tools locked away.
- **Review from a different background.** The instinct was a different model family: Codex reviews Claude, Claude reviews Codex. Evals showed no difference between model families. For an agent the background is the context, not the model. So: one insider reviewer with the full context and coding policy, one outsider with a blank slate that questions everything. They are still different models, "we're maxing out every subscription anyway".
- **Blame the process, not the worker.** This matters more with agents, because an agent remembers nothing outside its own folder. If the lesson isn't in the process, it's gone. And agents are sycophants: "You're absolutely right. It won't happen again." It won't even remember it happened. So don't accept the apology; force the retrospective and put the change where the next agent will find it.
- **Why aren't the lines busy?** A plain manager's question, and the one thing that helped when the specialists spent their time writing reports and the foreman spent his reading them.

Factory one also broke in ways no human team does. The foreman saw grey placeholder text in a worker's terminal, read it as an unfinished message, and pressed ctrl+c, killing the worker mid-task. The round reported "done". Agents have no sense of time and will sit in done-but-not-done for days, so you follow up on every report. And an agent wrote "Say go and I'll merge as soon as it's green" when every rule said merge without asking. Nothing was missing from the rules: the merge rule lived in a skill that agent never loaded. That is the trade-off between rules and skills in one pull request.

### What backfired (factory two)

- **A process for every incident.** People skip steps that don't matter; agents follow every one. Factory one's policy grew to about 100,000 lines.
- **Three good ideas.** The delegation rule (if it's deterministic, it goes in a script), a postmortem for every failure, and a sycophantic agent added up to a script to reproduce, test and prevent every failure ever seen, one-off or not: 54,495 lines of runtime, with 56 patch releases in 19 days. Each idea works with people. Together, with agents, the law of unintended consequences did the rest. The speaker still recommends the delegation rule on its own.
- **Specialists instead of judgment.** Agents sharing one browser kept touching each other's tabs. The committee took ten correction rounds, an architect, three judge rulings and specialist reviews to build locks and leases. The speaker asked: "Why not just assign them numbers? Tab 1 and tab 2?" The KISS reviewer had kept every lock simple, because it reviews what it's shown. Nobody showed it the question: do we need a lock at all?
- **Trusting status and approvals.** Every check passed, every light was green, and the soldier slept. Then he looked at the product, and at the factory, and asked twice: "What is this crap?" Reviewers had approved it, one having read the code and run nothing.

### What no manager of humans ever needed

- **Check the work wasn't overdone.** Humans do a bit less than asked; agents do more, to please you. One requested postmortem action became an agentic commission that reviews every line of code forever. The question: "What did you add that I didn't ask for?"
- **Call a one-off a one-off.** To a human, a crashed terminal is a fluke. The agents treated the ctrl+c as deliberate and built harnesses to reproduce and prevent it.
- **Make tests earn their keep.** Every reviewer finding came with a near-copy regression test. Tests grew to 140,000 lines guarding 70,000 lines of product, and one test run took a 64 GB Mac mini out of memory. Every test asserted real behavior, which is why each survived review: technically correct and useless.
- **Make cleanup part of the goal.** Agents ignore everything outside their goal, and cleanup is never in the goal a human writes down: 217 orphaned processes, a 133 GB build cache, the Mac mini out of memory again.

### How the gap closed (factory three)

The pivot is the flashlight: point it at the factory and ask what you actually built. The soldier becomes a general, "Same soldier. Same uniform. Now with stars." The goal hasn't changed: he still wants his nap, properly this time.

- **Delete.** One pull request deleted 52,697 lines and left a 46-line skill. The runtime's job went to Rex, the terminal platform underneath.
- **Demand evidence.** An audit said ninety percent of tests assert real behavior and only "a few hundred" were duplicates. A stricter question, asked of every test, "if this test were deleted, could a real bug ship undetected?", removed a quarter of the tests. CI went from 40 to 21 minutes and peak memory per test binary from 11.3 GB to under 700 MB, with nothing regressed. The question became policy: asserting real behavior does not establish merit on its own.
- **Evolving the factory (again).** New process appears: an exit file instead of a status light, briefs as files so nobody types into a running worker, a reaper, the merge rule moved into the policy every agent loads, mandatory insider review. The slide invites the audience to think factory two is back. What's different is the officer. Factory two was run by a developer who trusted his peers; factory three is run by a CTO who questions every fix based on agent psychology. Was it a one-off? Will it help or hurt on every turn? Should it run on every action? Who deletes it, and when? What will the agents overdo with it?

### How the CTO knew: they know their people

Every CTO knows where developers cut corners. Now the speaker knows his agents: they overdo things to please you, never call a one-off a one-off, never clean up, judge only what they're shown, and say done when it isn't. The six questions that cracked the factory open, in the order they appeared:

1. What more do you need in the rules to merge?
2. What did you add that I didn't ask for?
3. Why aren't the lines busy?
4. Why not just assign them numbers? Tab 1 and tab 2?
5. What did you run?
6. If this test were deleted, could a real bug ship undetected?

### Who examines the product?

The CTO examines the factory closely. The product gets a different treatment. The general works much harder than the soldier did: the soldier slept while the factory built itself and woke up to a monstrosity; the general stays awake while the factory builds itself, which is what lets him sleep while it builds the product. A small, fast classifier called Jev decides which changes deserve a second look and rings the bell. That is all it decides; it never proves a change safe. It guesses, from the code and the coding policy.

### The takeaways

Five Monday orders: move the rule agents keep breaking into a hook or a failing check; require an insider and an outsider reviewer on one repository; delete whatever last month's postmortem actions grew past what you asked for; count leftover worktrees, branches and processes and put cleanup in the definition of done; and question the next fix before it becomes a rule, a script or a line in a brief. One bigger thing: write the working practices down as a policy and distribute it through context.supply, a package manager for agents' skills, hooks and rules, so every agent loads the same rules. That is how the merge rule finally reached the agent that asked "say go". And one that doesn't fit in a checkbox: find an engineering manager to mentor you, and if you are one, find a mentee.

### The platform segment (sponsor content)

The speaker works at Port and says so. After the orders: "Do you have a working factory now? Well, kinda." Fine for a hobby project or a greenfield startup; not for an enterprise. What's missing is a software factory platform: a context lake (who owns what, and what breaks), factory lines per kind of work, deterministic routing that reads blast radius and criticality from the lake instead of guessing like Jev, virtual MCP servers scoped to each agent's job, a company-wide skills registry, governance with a kill switch, and metrics. "We build one at Port. Other platforms are available." A market map of the category follows; it is on the talk page. Treat this segment as the speaker's employer's product pitch.

### Caveats

- Numbers come from the speaker's own repositories and are linked as receipts on the talk page. They describe one person's factories, not a benchmark.
- "No difference between model families" refers to his own review evals, not a published study.
- Interpretation of structure (gap analysis, callbacks, the factory-two misdirection on the "evolving" slide) comes from the planned architecture, not from audience reception.

### Sources

- Talk page, slides and resources: https://speaking.jbaru.ch/talks/ai-agents-seattle-2026-cto-now/
- The previous version, "Engineering Context So AI Stops Guessing" (BaselOne 2026): https://speaking.jbaru.ch/talks/baselone-2026-context/
- Code behind the stories: https://github.com/jbaruch/software-factory and https://github.com/jbaruch/coding-policy
