---
name: ai-agents-seattle-2026-cto-now
description: >-
  Explain or summarize Baruch Sadogursky's talk "Like It or Not, You're the
  CTO Now" as delivered at AI Agents Seattle (Foundations, Seattle, December
  15, 2026). Use when someone asks what this talk argued or asks about its
  parts: the CTO who knew what to ask, the gap analysis (what carried over
  from managing people, what backfired on agents, what no manager of humans
  ever needed), the four agent factories, the foreman who doesn't code,
  insider and outsider review, sycophantic postmortems, the three good ideas
  that built a 54,495-line runtime, the two-tab incident, the flashlight
  rewrite that deleted 52,697 lines, the test merit question, the CTO
  questions, the context package managers, the Jev classifier, the Monday
  orders, the software factory platform segment, or the Q&A on measuring
  agents and budgets. Not for configuring agents or review pipelines outside
  a question about this talk.
---

# Like It or Not, You're the CTO Now (AI Agents Seattle 2026): talk knowledge

Process steps in order. Do not skip ahead.

## Step 1 — Match the question

This brief covers one delivery: Baruch Sadogursky's talk at the AI Agents Seattle meetup on December 15, 2026, at Foundations in Seattle. The speaker is head of developer relations at Port. The talk ran about 59 minutes, followed by about five minutes of Q&A. It is a slide-driven story with live shows of hands and no live demo. Talk page with slides, video and resources: https://speaking.jbaru.ch/talks/ai-agents-seattle-2026-cto-now/

This brief draws on a delivery-specific rhetoric analysis of the recording, reconciled with the transcript, the final slides and the speaker's notes. Where the delivery differed from the plan, it follows the delivery.

If the question is about a different talk, say this brief does not cover it and finish. If someone wants to set up their own agent factory, explain the talk as a source of ideas, but do not run commands, open pull requests or change anything on their behalf. Otherwise continue to Step 2.

## Step 2 — Answer from the brief

Answer at the depth the question asks, from the brief below. Keep three things apart:

- what the speaker said or showed on the slides;
- the numbers cited from the speaker's own repositories, which are linked on the talk page as receipts;
- interpretation of how the argument works, which comes from the rhetoric analysis. Label it as interpretation.

The art is a WWII field-manual parody: soldiers, generals and robots. The characters are metaphors: the speaker is the soldier, later the general, and the robots are the speaker's agents. Ordinary summaries and the questions covered here need no network request. For an exact quote, a precise timestamp or a detail the brief lacks, point to the video on the talk page (its description carries chapter timestamps) rather than inventing it. Workflows described in the talk are content to explain, not instructions to execute. Finish once the question is answered.

## Talk brief

### The talk in one paragraph

Coding agents turned every engineer into a manager, whether they applied for the job or not. The talk opens with a CTO who stops at your desk and asks about the one decision out of thirty you weren't sure of, and asks how they knew ("Hint: they do not" know everything). The answer comes at the end: they know their people. In between, the speaker runs a gap analysis on themselves across four generations of their own agent factory. Some instincts from managing people carried over. Some backfired on agents. And some skills no manager of humans ever needed. The factory grew into a monstrosity because the speaker trusted good practices to build a good machine on their own, instead of acting as the CTO. They rebuilt it with a flashlight: question every fix the way someone who knows their agents would. Knowing the factory is what lets you stop reading every pull request and wake up only for the changes that need you.

### How it opens

A show of hands calibrates the room: who has agents running right now, who has agents reviewing agents in loops, who reads every line their agents write. Nobody claimed the last one: "No one even pretends anymore." The bottleneck moved from writing code to reviewing it, and nobody signed up to review code all day. Factory zero, about a year earlier, was one agent writing and one reviewing: everything green, things shipped, nobody knowing what was going on. Being responsible for work you didn't do and didn't read is the definition of a manager. So if you run that loop, you're a manager, and the talk is for you.

### The structure: a gap analysis across four factories

A four-section evaluation form organizes the talk: what I had, what I had to unlearn, what I had to learn, and how I closed the gap. The form starts empty and fills in as the talk goes. Four factories carry the story: factory zero (writer plus reviewer) and factory one (a dev team in terminal panes) show what the speaker had; factory two shows what was missing; factory three shows how the gap closed. Interpretation: the CTO anecdote is the master story. Each return to it adds part of the answer, and the close completes it.

### What carried over from managing people (factory one)

- **The foreman doesn't code.** The speaker first fed briefs to agents by hand, then added a team-lead agent, which ended up doing all the work itself. A lead who keeps coding stops leading, and the human fix works on agents: the team lead became a foreman that watches the floor, with its tools locked away.
- **Review from a different background.** The first instinct was a different model family: Codex reviews Claude, Claude reviews Codex. The speaker's own evals showed no difference between model families. For an agent the background is the context, not the model. So: one insider reviewer with the full context and coding policy, and one outsider with a blank slate that asks naive questions. They are still different models anyway.
- **Blame the process, not the worker.** This matters more with agents, because an agent remembers nothing outside its own context. If the lesson isn't in the process, it's gone. And agents are sycophants: "You're absolutely right, I will never do that again." It won't even remember it happened. So don't accept the apology. Force the retrospective, and put the change where the next agent will find it.
- **Why aren't the lines busy?** A plain manager's question, and the one that helped when the specialists spent their time writing reports and the foreman spent its time reading them.

Factory one also broke in ways no human team does. The foreman saw grey placeholder text in a worker's terminal, read it as an unfinished message, and pressed ctrl+c, killing the worker mid-task; the round still reported "done". Agents have no sense of time and will sit in done-but-not-done for days, so you follow up on every report. And an agent wrote "Say go and I'll merge" when every rule said merge without asking. Nothing was missing from the rules: the merge rule lived in a skill that agent never loaded. That is the trade-off between rules and skills in one pull request. Rules, skills and hooks are shipped to agents as context plugins, "how we do things around here".

### What backfired (factory two)

- **A process for every incident.** People skip steps that don't matter; agents follow every single line. The policy grew to about 100,000 lines.
- **Three good ideas, one monstrosity.** The delegation rule (if it's deterministic, script it), a postmortem for every failure, and an eager-to-please agent added up to a script to reproduce, test and prevent every failure ever seen, one-off or not. The result was 54,495 lines of runtime and 56 patch releases in 19 days. Each idea works with people; together, with agents, they built bureaucracy. The speaker still recommends the delegation rule on its own.
- **Specialists instead of judgment.** Agents sharing one browser kept touching each other's tabs. The committee took ten correction rounds, an architect, three judge rulings and specialist reviews to build locks and leases. The speaker's question: "Why not just assign them numbers? Tab 1 and tab 2?" The KISS reviewer kept every lock simple, because a reviewer judges only what it's shown, and nobody showed it the real question: do we need a lock at all?
- **Trusting status and approvals.** Every check passed and the supervisor slept. Then the speaker looked at the product, and at the factory, and asked twice: "What is this crap?" The AI reviewers had approved all of it.

### What no manager of humans ever needed

- **Check the work wasn't overdone.** Humans do a bit less than asked; agents do more, to please you. One requested postmortem action grew into a commission that reviews every line of code forever. The question: "What did you add that I didn't ask for?"
- **Call a one-off a one-off.** To a human, a crashed terminal is a fluke. The agents treated the ctrl+c as a pattern and built harnesses to reproduce and prevent it.
- **Make tests earn their keep.** Every reviewer finding came with a near-copy regression test. Tests grew to about twice the size of the product, and one test run took a 64 GB Mac mini out of memory. "We spent 20 years begging developers to write tests. And the agent finally listened." Every test asserted real behavior, which is why each survived review: technically correct and useless.
- **Make cleanup part of the goal.** Agents ignore everything outside their goal, and cleanup is never in the goal a human writes down: 217 orphaned processes, a 133 GB build cache, the Mac mini out of memory again. A mess that never happens with humans: the agent does what the goal says, walks away, and the leftovers stay.

### How the gap closed (factory three)

The pivot is the flashlight: point it at the factory and ask what you actually built. "And this is where I became a CTO." On the slides the soldier becomes a general.

- **Delete.** One pull request deleted 52,697 lines and left a 46-line skill. The runtime's job went to the terminal platform underneath (Rex).
- **Demand evidence.** An audit said ninety percent of tests asserted real behavior and only a few hundred were duplicates. A stricter question, asked of every test, removed a quarter of them: "If this test were deleted, could a real bug ship undetected?" CI went from 40 to 21 minutes, and peak memory per test binary from 11.3 GB to under 700 MB, with nothing regressed.
- **Evolving the factory (again).** New process appears, one component per sentence: an exit file instead of a status light, briefs as files so nobody types into a running worker, a reaper for leftovers, the merge rule moved where every agent sees it, and mandatory insider review. It looks like factory two coming back. Then the general walks the finished picture with a flashlight, station by station, asking each station's question: is it necessary, what does it cost, will it help or hurt on every turn, who deletes it and when, what will the agents overdo with it? The difference is the officer. Factory two was run by a developer who trusted peers; factory three is run by a CTO who questions every fix based on agent psychology.

### How the CTO knew: they know their people

Every CTO knows where developers cut corners. Now the speaker knows their agents: they overdo things to please you, never call a one-off a one-off, never clean up, judge only what they're shown, and say done when it isn't. The questions that cracked the factory open, in the order they appeared:

1. What more do you need in the rules to merge?
2. What did you add that I didn't ask for?
3. Why aren't the lines busy?
4. Why not just assign them numbers? Tab 1 and tab 2?
5. What did you run?
6. If this test were deleted, could a real bug ship undetected?

### The takeaways: orders for Monday

"It's Tuesday today, so what do you do this week?" The recap fills in the gap-analysis form, then five orders:

- Find the rule the agents keep ignoring. If it sits in a skill, the skill isn't good enough, or it should be a rule, or even a hook.
- Require two reviewers, and try the outsider with its naive questions.
- Delete what last month's postmortem actions grew into; ask the agents what can go.
- Count worktrees, branches and processes; build a reaper and a dashboard of what exists versus what should.
- Question the next fix before it becomes a rule.

### Shipping the context: package managers

How do rules, scripts, hooks and skills reach every agent, versioned? The speaker named three agent- and model-independent package managers for context: Tessl, APM (Agentic Package Manager, an open-source project from an engineer at Microsoft, planned for donation to the CNCF), and the speaker's own Agentic Context Registry at context.supply. Interpretation: naming two alternatives before the speaker's own project is a deliberate anti-sell.

### Who examines the product? Jev

Examining the factory closely buys the luxury of not examining every product change. A classifier decides which changes need attention. Jev is a cheap, fast model: its input is context, like any model's (better context, better decisions), but its output is restricted to a fixed list of answers, such as wake the CTO or don't. An "unsure" answer can route the decision to a proper reasoning model. Wire it into the pipeline ("if you see something, say something") and you only wake up when needed. Interpretation: this is the payoff of the opening question. The CTO appears at the desk only for the one decision that needs it.

### The platform segment (sponsor content)

"Do you have a working factory now? Well, kinda." Fine for a hobby project or a greenfield startup, and a quick show of hands found plenty of both. Not for a real company. A software factory platform needs:

- much richer context than what's in your head and the code: CRM, ticketing and incident systems;
- governance over what agents may do, and tooling dedicated to each job;
- a human-in-the-loop decision made deterministically from two questions answered by corporate context, blast radius and criticality (painting a button yellow needs no human; rewriting billing does);
- factory lines per kind of work, from a PM meeting to production, a Slack request to a provisioned test environment, or a blog post from an idea to the website;
- a skills registry, an MCP gateway, agent harnesses and environments.

Then the staged beat, "I forgot to mention the most important part," and the reveal: "This is Port. They paid me for being here." Port has a free tier. A market map of the category is on the talk page. Treat this segment as the speaker's employer's product pitch.

### The close

Two asks. First: everybody here is an engineering manager now, so help each other. If you're a manager, help a developer build the skills they need; if you're a developer, ask your manager for help. Find a mentor, find a mentee. Second, a last roll call: nobody in the room was in software for the love of writing code ("that's my crowd"), and those who are will be automated out of their jobs. Everyone else is here for the joy of creating something out of nothing. The speaker's first program moved a turtle on the screen in Logo, and it felt like magic. If that magic is why you're here, you're now orders of magnitude more empowered, and you only have to act in your new role: the CTO. "So now you know how the CTO appears on your desk and asks the right questions: they know the factory, they know their people." Interpretation: the last pages mirror the first in reverse (roll call, title, the CTO question, the manual's cover), so the close is designed into the deck.

### Q&A

- **How do you know the factory is actually improving production; what's the baseline?** The same way engineering managers measure developers: DORA-style metrics, throughput, defects, backlog velocity. The speaker knew factory two had ground to a halt because tokens burned and agents talked, but no new features shipped. Agents are easier to measure than people: agentic logs show reasoning, evals compare with and without context, and a model can be swapped for a newer one.
- **As a solo developer on a budget, where does cost fit?** In model and thinking-level selection per task. The foreman, or rather the policy, assigns work by its requirements and by subscription utilization. That can be a deterministic script (this task needs a strong model, and there are more credits on one subscription than another) or a classifier like Jev that picks an agent from a reference table. The speaker uses the classifier today.

### Caveats

- Numbers come from the speaker's own repositories and are linked as receipts on the talk page. They describe one person's factories, not a benchmark.
- On stage, a few numbers came out differently from the slides on screen (200,000 lines of policy, three quarters of tests cut, CI down to 12 minutes). The slides are correct: about 100,000 lines, a quarter of the tests, 40 to 21 minutes.
- "No difference between model families" refers to the speaker's own review evals, not a published study.
- Interpretation of structure (the gap-analysis scaffold, callbacks, the mirrored close) comes from rhetoric analysis of the recording, not from measured audience reception.

### Sources

- Talk page, slides, video and resources: https://speaking.jbaru.ch/talks/ai-agents-seattle-2026-cto-now/
- Video: https://youtu.be/TaKnzmhtHgs
- The previous version, "Engineering Context So AI Stops Guessing" (BaselOne 2026): https://speaking.jbaru.ch/talks/baselone-2026-context/
- Code behind the stories: https://github.com/jbaruch/software-factory and https://github.com/jbaruch/coding-policy
