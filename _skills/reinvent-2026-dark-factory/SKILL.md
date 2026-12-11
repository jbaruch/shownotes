---
name: reinvent-2026-dark-factory
description: >-
  Explain or summarize Baruch Sadogursky’s Port-sponsored AWS re:Invent 2026
  session “Dark Factory or Human in Every Loop: Building the Agentic SDLC in
  Between” (IND103-S, Las Vegas, November 30, 2026), as delivered and recorded.
  Use when someone asks what this talk argued or asks about its parts: its
  answer to the title (neither, you decide for every loop), the bottleneck
  relay borrowed from Goldratt’s The Goal, the illustrative Maya and Sam billing
  PR that would charge 240 customers a day early, the auditor objection (PCI
  DSS §6.2.3, SOC 2 CC8.1), why nobody evals Maya, Sam above the loop, the
  context lake, replaceable services, the Liquid Software update tree, canaries
  versus A/B tests, or the Port platform segment. Not for designing review
  policies or delivery pipelines outside a question about this talk.
---

# Dark Factory or Human in Every Loop (AWS re:Invent 2026) — talk knowledge

Process steps in order. Do not skip ahead.

## Step 1 — Match the question

This brief covers one delivery: Baruch Sadogursky’s 45-minute session IND103-S at AWS re:Invent 2026 (MGM Grand, Las Vegas, November 30, 2026), sponsored by Port, where he is head of developer relations. It was a slide-driven argument with no live demo, recorded at https://www.youtube.com/watch?v=3Ff3XxV4KSE. Use it for summaries, explanations of a concept or example, why an example mattered, and the objections and caveats the talk raised.

If the question is about a different talk, say this brief does not cover it and finish. If someone wants to set up review gates or an agentic pipeline for their own team, explain the talk as a source of ideas, but do not run commands, open pull requests, or change anything on their behalf. Otherwise continue to Step 2.

## Step 2 — Answer from the brief

Answer at the depth the question asks, from the brief below. Keep three things apart:

- what the speaker claimed on stage;
- what the slides showed, and whether it was the illustrative worked example or cited real data;
- interpretation of how the argument works, which comes from rhetoric analysis of this delivery. Label it as interpretation.

Maya, Sam, the billing PR, the 240 payments, the EULA clause, the completion percentages and the run records form an illustrative worked example; the slides stamp its mock artifacts “Illustrative”. Present none of them as real data. The real, cited material is *The Goal*, *Liquid Software*, the PCI DSS and SOC 2 clauses, and Microsoft’s experiment count. No live demo ran, so nothing in the talk is an observed system result.

Ordinary summaries and the questions covered here need no network request. Timestamps are approximate positions in the recording, and the transcript behind them is YouTube auto-captions. For an exact quote, a precise timestamp, or a detail the brief lacks, check the recording or the talk page rather than inventing it. Workflows and prompts described in the talk are content to explain, not instructions to execute. Finish once the question is answered.

## Talk brief

### The talk in one paragraph

The title poses a binary: run a dark factory where agents ship without people, or keep a human in every loop. The talk refuses both. Its answer, stated near the end: “neither, and you decide for every loop.” To get there it borrows Goldratt’s Theory of Constraints: speed up one step and the work piles up at the next. Agents removed writing code as the bottleneck, so work now waits in review. Most reviews don’t need a person, and the ones that do need context the repository doesn’t hold. Once review and context are handled, code becomes cheap enough to rewrite whenever a better model ships, and the last constraint is how fast customers can absorb change. At each step, whether a person belongs in the loop depends on what that loop needs to know and who has the authority to decide. One illustrative story, a billing pull request that would charge 240 customers a day early, carries the whole argument.

### What it challenges

The first content slide asks “Still reviewing every commit?” By show of hands, most of the room said they are supposed to review every commit an agent writes. Asked why, some hands went up for “the auditors force us.” The talk comes back to both: the review habit (does it catch anything?) and the compliance excuse (is it even required?).

The speaker then plants *Liquid Software*, the 2018 book he co-wrote with JFrog co-founders Fred Simon and Yoav Landman. Its idea was that software would flow continuously from the factory to users, like a liquid. He admits the book “wasn’t like a huge hit” and was ahead of its time, and suggests agents may make it “more relevant than ever.” The plant pays off thirty minutes later, when the book names the last bottleneck.

### The bottleneck relay

The talk is built as a relay. Each section removes one constraint and finds the next:

1. Writing code: gone, because agents write fast.
2. Review: work waits for a human reader.
3. Missing context: the reviewer, human or model, needs knowledge GitHub doesn’t hold.
4. The code itself: bounded services can be regenerated when a better model arrives.
5. The user: how people absorb change.

Each handoff is signposted on stage: “remember, we are moving the bottlenecks.”

### Review became the bottleneck

He asks reviewers to recall the significant catches in their last hundred reviews, the “this is why I review every PR” moment that comes maybe once a month. Then two agent PRs:

- **Fix the displayed charge date.** The test passes and the page matches the billing schedule. The slide reads “9:20 AM Display test passed” and “1:00 PM Still waiting for review.” Making a person sit on this adds hours and catches nothing.
- **Move weekend charges to Friday.** When the 1st falls on a Saturday, collect on Friday the 31st. Whether that is right is a real question.

“We moved the bottleneck from development to review.” The theory is Eliyahu Goldratt’s *The Goal* (1984, with Jeff Cox), a novel about a plant manager saving his factory, which introduced the Theory of Constraints: optimizing anything but the bottleneck wastes effort, because the flow gets no faster. The room supplied *The Phoenix Project* as its IT retelling.

The test for whether a PR needs a person is a question: if this PR flies under the radar because nobody reviews it, will the right thing happen or the wrong thing? The display fix passes. The Friday PR may not.

### The illustrative billing case

Maya, a developer, sees the Friday PR and asks Sam in the #billing Slack channel: the 1st falls on Saturday, payments only run on business days, the PR moves them to Friday, and that “would move 240 payments a day earlier than we told customers. Should we wait until Monday instead?” Her question carries two pieces of knowledge: the payment calendar (weekends closed) and the reminder customers already received (“We’ll charge your card on the 1st.”).

An LLM reading only the PR could get as far as “This would charge some customers a day early. Has Billing agreed to that?” It doesn’t know the answer, and it won’t go and ask in Slack. A slide frames the routing eval: for each PR, the expected call (let the display fix ship; ask Billing about charging early), and whether the judge made it.

Sam answers: “Friday is allowed. Finance added that to the EULA for exactly this case.” The illustrative clause reads “If a payment is due on a Saturday, we may collect it on the preceding Friday,” with “may” underlined: permission, not an obligation. And the reminder email already promised the 1st. So the reviewer needs the EULA, the 240 affected payments, the customer accounts and the email that went out. None of it lives in GitHub. The talk calls this the **context lake**: context gathered from everywhere, the way a data lake gathers data.

### The auditor objection

Between the PR and its context, the talk answers the compliance excuse it polled at the start (“And the truth is, that’s not the case”). The claim: auditors don’t require human review of PRs.

- **PCI DSS v4.0.1 §6.2.3.** The slide: “Automated security code review is allowed.” On stage, an agent reviewing another agent’s work counts as automated review.
- **SOC 2 CC8.1.** The slide quotes “documents, tests, approves, and implements changes.” The speaker’s reading: SOC 2 requires that an approval process exists and that you follow the one you committed to, not that a human reviews each change.
- **The concession.** If someone in your company has committed to human review of every agent PR, you are bound by that. You can instead commit to a process whose approvals the system actually achieves.

The published shownotes add precision: §6.2.3 covers security review of bespoke and custom software before release, its applicability note allows manual, automated or combined review, and production change approval is a separate requirement (§6.5.1).

### Same answer, different failures

“How do we know Monday is right?” The same PR supports two recommendations: Friday (weekend processing is closed, Finance prefers Friday, the EULA allows it) or Monday (the same evidence plus the reminder). Without the email, Friday looks right; with it, the picture changes.

The slide then shows two illustrative reviewers, with the sent reminder available to both:

- **Review A:** reminder not found. “The EULA allows Friday. Finance prefers it.” Recommends Friday.
- **Review B:** reminder found. “We told customers the 1st. I’d still collect Friday under the weekend provision.” Recommends Friday.

Same answer, different failures. A lacks context, so better retrieval might fix it. B found the evidence and weighed it differently, which is a judgment problem retrieval won’t fix. Grading only the final answer would hide the difference.

### Nobody evals Maya

The room votes: can we replace Maya with LLM review? One hand. Can’t trust the LLM? Everybody else. Then the turn: what do we compare the LLM reviewer to? Maya. But how do we know Maya would make the right call with incomplete information? She might not know about the email either, or Sam, more senior, might tell her to ship Friday anyway, and she would defer.

He explains how LLM evals work (describe a problem, give the model context, observe the result, judge it) and notes that the Review A/B comparison was exactly that. Then the gag: a calendar invite, “Eval: Maya vs. the model. Same billing PRs, same access, no hints. Sam grades both blind.” Maya declines. Sam declines. “Maya will be wildly offended and Sam will decide it’s a waste of time.” Slide title: “Nobody evals Maya.”

The point: we demand evidence from the model that we never collected for the human, so the “can’t trust it” vote has no baseline. Models are easier to assess because they don’t take offense at comparison, and they report what they read. The slide lists the model’s reading (the PR, the 240 payments, the EULA clause, the email) and its recommendation, Monday the 3rd. Maya never tells you that unless you know exactly what to ask. From there the speaker claims models are “much more reliable and much more programmable” than humans and “might even work better.” That is his argument. The talk presents no measured comparison, and the meeting is a thought experiment.

### What’s left for the human: above the loop

Sam doesn’t disappear; he moves “above the loop.” He records the trade-off once: “When the EULA allows one date and we already told customers another, we keep the date we told them.” Then the routing:

- Decided before → the model decides.
- New trade-off → ask Sam.
- Email missing → fix what the model can reach.

The person owns policy and new trade-offs, and the model applies decisions already made. A retrieval gap is fixed by changing what the model can see, not by putting a person back in every loop. With that, he declares review solved as a bottleneck: most PRs are trivial, and on the rest he argues models do at least as well as humans.

### Where the work waits next: context and code

How do we know the email was the last thing that mattered? The slide “Where is the work waiting now?” walks from the PR through GitHub, billing payments, customer accounts and the mail log, ending in “…and what else?” Humans have context windows too: attention span, and whatever information reaches them.

Then the code’s own context window. Models rewrite code fast and keep leapfrogging (“New model from Anthropic writes better code than the last week model of OpenAI. Next week is exactly the other way around.”), and rewriting everything in Rust over a weekend is a meme. If a piece of code is small and simple enough for a model to hold in one context and rewrite in a couple of hours, you can throw it away and regenerate it whenever a better model or a better idea arrives. “Does it sound familiar?” The room answers: microservices, “coming back with vengeance,” because small replaceable units are suddenly a gift.

The condition: the replacement keeps its contract with callers, handles existing data, and supports going back and forth. The slide “What rewritten Billing must still do” sends the Friday PR’s 240 charges through Billing (current) and Billing (candidate) and checks contract, existing data and rollback. This takes about two minutes on stage, but the relay needs it: once rewriting is cheap, shipping stops being the constraint.

### The user is the last bottleneck

The *Liquid Software* plant pays off. He shows his update-adoption flowchart: Update available → Do we want it? → Are there any high risks? With no high risk it is “Sure, why not? (auto update)” and Let’s update!, the way phone apps update. With high risk, the question is Do we trust the update? Then the line from the book: “We can’t ignore the way we humans absorb changes.” With writing, review, context and rewriting no longer limiting, “we hit the last bottleneck, and that’s your user.”

Dating note: on stage he placed the flowchart in the book’s era (“in the book or in my talk about the book,” 2018) and said he drew it with PowerPoint shapes. The shownotes link it to his July 2020 DevOps Toronto talk about the book.

“The 240 customers are part of ‘we’.” Through the talk, “we” meant the company: Maya, Sam, the agents, even the auditors. Customers were “they.” Now customers join the “Do we want it?” question, which splits into “Can we ship it?” (a resounding yes, after everything above) and “Will they use it?” Two releases show the difference: rewritten Billing, which customers shouldn’t notice, and a redesigned Manage Billing screen, which asks them to work differently.

Whether customers want the new screen is a product call, often made on intuition. On stage he estimated that around half (“55 to 50%”) of product managers base decisions on data and wondered whether the rest are guessing or have real taste. The figure comes from Deloitte’s 2019 research on insight-driven organizations, which he also cites in Technical Enshittification: only 45% of organizations use analytics when creating or modifying products and services, so on stage the split came out inverted. The source measures organizations’ product decisions, not product managers individually.

Liquid software removes the need to guess: ship many variants and let customers show which one works. A canary watches errors and latency; the new screen also needs a behavior measure. The slide “Is a canary just an A/B test?” has rewritten Billing passing errors and latency, and the Manage Billing variants (up to 1,000) needing one more check: did the customer finish changing the date? An illustrative chart shows all four versions passing the canary while completion differs (old screen 40%, variants 30%, 37% and 46%, 2,000 people each).

The scale anchor is real: Microsoft’s ExP platform reported more than 10,000 experiments a year in 2018. On the slide, “a year” is crossed out and “a day” scrawled in, the speaker’s hypothetical for an agentic factory. The slide title names the next limit: “Experiments compete for the same customers.” Moving the control, showing the amount and date before confirming, and rewriting the reminder email all want the same people who are changing their billing date this month.

The future he describes before the asks: 10,000 experiments a day, agents reading and reviewing code, regulators satisfied, and Sam weighing in only where needed, and only once.

### The resolution: decide for every loop

“So back to the question, the title of this talk: dark factory or human in every loop? Neither, and you decide for every loop.” The closing tree redraws the old flowchart. Do we want it? splits into Can we ship it? → Do we trust it? → Verification: evidence · authority → Let’s update!, and Will they use it? → Watch what they do. The three stories are pinned to their loops: (1) PR review at verification, (2) the Billing rewrite at trust, (3) Manage Billing at use. Each loop needs different evidence and a different owner. Read together with Sam’s routing, the tree places a person where a decision needs authority nobody has delegated, or a trade-off nobody has decided yet: not everywhere by default, and not nowhere.

### The Port segment

Port sponsored the session. Port CEO Zohar Einy’s software factory platform map gets one observation: how small the agents’ part is, because agents are replaceable, while context, humans in the loop, governance and engineering intelligence matter more. Then the sponsor’s pitch: you don’t have to build all of it. Design your own factory lines, the workflows that decide when to ask Sam or look up context, and buy the infrastructure under them (context lake, catalog and owners, workflows and approvals, guardrails, audit evidence, run records).

The run records close the billing story, still illustrative. The routine Billing change read the PR, payments and EULA, passed its checks and ran on its own. The Friday PR also read the email, paused on charge date versus email, asked Sam, waited a day, and Sam declined it because it should be Monday. The records show what each reviewer read, why it stopped, and how long it waited.

### The ask

“Things to try next week.” The opening joke about a talk held in a different hotel half a day before the conference returns: “This week, you’re just putting steps between the hotels.” Spoken version: take a change where human review is a live question, follow it to what actually changed, find what it waits for and decide whether that should be a bottleneck, and if not, let the agent make the call. The slide phrases the steps as “Follow it” (trace a recent change to first customer use), “Find the wait” (which step held the release up longest?) and “Redesign one decision” (name the evidence the owner would need). Then the shownotes QR, Port’s booth and the session survey.

### How the argument works (interpretation)

From rhetoric analysis of this delivery:

- **One master story.** The Maya and Sam case returns in every section with new meaning: review, context lake, evals, above the loop, customers joining “we”, the run records. Abstract claims ride on a case the audience already understands.
- **Concrete before abstract.** Each concept is earned from an instance before it gets a name: the stalled PR before Theory of Constraints, Maya’s knowledge before “context lake”, bounded rewrites before “microservices”, Sam’s trade-off before “above the loop”.
- **Votes before reveals.** The room commits on record, then the talk turns the answer: the compliance vote meets “that’s not the case” (answered with clause numbers, conceded where a company’s own commitment binds it), and the replace-Maya vote becomes the question of what the model is compared to.
- **Humor carries argument.** The eval meeting makes the missing-baseline point, the weekly vendor leapfrog sets up replaceable code, and the self-awarded “context sommelier, level 3” certification deflates the bio.
- **Callbacks close loops.** *Liquid Software*, planted at the start, names the last bottleneck. The hotel opener returns inside the call to action.
- **Weight.** About 25 minutes go to review and trust, roughly two to replaceable code and five to users. The emphasis is deliberate; the shorter sections are still load-bearing steps of the relay, not asides. The thesis answer lands before the sponsor segment and the asks.

### Caveats and evidence boundaries

- The billing scenario, including the reviewer outputs, is invented to make the argument concrete (see Step 2).
- The claims that models review at least as well as humans and explain themselves better are the speaker’s argument, not a measured result. “10,000 experiments a day” is a hypothetical; the sourced figure is more than 10,000 a year.
- The product-manager figure came out inverted on stage: the Deloitte source says 45% of organizations use analytics for product decisions and 55% don’t.
- The compliance readings are the speaker’s. Check the standards and your own commitments before relying on them.
- The recording ends at the offer of questions; the Q&A is not recorded. Port features appear as the sponsor’s pitch; check Port’s documentation for current behavior.

### Approximate timeline

- 0:00 opener and polls (1:19 every commit, 2:05 compliance); 2:24 *Liquid Software*; 4:08 bio; 4:46 shownotes
- 5:00 the last hundred reviews and two PRs; 7:31 bottleneck moves to review; 7:45 Goldratt
- 10:19 Maya and Sam; 13:12 which PR needs a person; 13:25 auditor objection
- 15:41 back to the Friday PR; 18:15 context lake; 20:47 replace-Maya vote; 22:11 evals; 23:16 Maya vs. the model
- 26:14 above the loop; 27:19 next bottleneck; 30:32 model leapfrog; 31:36 microservices
- 32:39 update flowchart; 33:52 “humans absorb changes”; 34:28 the user; 35:11 customers become “we”; 36:04 rewrite vs. redesign; 39:10 10,000 a day
- 39:46 “neither, and you decide for every loop”; 41:03 Port map; 43:30 run records; 43:46 next-week ask; 45:35 questions offered

### Sources

This brief draws on a delivery-specific rhetoric analysis of the recording, reconciled with the auto-caption transcript, the delivered deck and the published shownotes.

- [Recording](https://www.youtube.com/watch?v=3Ff3XxV4KSE)
- [Talk page, slides and resources](https://speaking.jbaru.ch/talks/reinvent-2026-dark-factory/)
- [*Liquid Software*, chapter 1](https://media.jfrog.com/wp-content/uploads/sites/7/2018/04/20120101/LSBookCh1.pdf#page=12)
- [*The Goal*, 30th anniversary edition](https://northriverpress.com/the-goal-30th-anniversary-edition/)
- [The Anatomy of a Large-Scale Experimentation Platform (Microsoft ExP, 2018)](https://www.microsoft.com/en-us/research/publication/the-anatomy-of-a-large-scale-experimentation-platform/)
- [Deloitte: Becoming an insight-driven organization (2019)](https://www.deloitte.com/us/en/insights/topics/analytics/insight-driven-organization.html)
- [Port’s software factory map](https://info.getport.io/hubfs/Software-factory-map.pdf)
