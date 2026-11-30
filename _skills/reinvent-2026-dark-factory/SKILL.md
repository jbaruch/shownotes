---
name: reinvent-2026-dark-factory
description: >-
  Explain or summarize Baruch Sadogursky’s AWS re:Invent 2026 session Dark Factory or Human in Every Loop. Use for questions about the billing PR, Maya and Sam, reviewer evals, Goldratt’s bottleneck, replaceable services, customer experiments, and how Port supports different approval policies on a shared platform.
---

# Dark Factory or Human in Every Loop — talk brief

Process steps in order. Do not skip ahead.

## Step 1 — Match the question

Use this brief for questions about Baruch Sadogursky’s AWS re:Invent 2026 session IND103-S. For a question about a different talk, clarify which delivery the user means. For this session, continue to Step 2.

## Step 2 — Answer from the brief

Use the example that answers the question. The brief draws on the prepared deck, speaker notes, and the planned argument. Maya, Sam, the billing changes, and the completion percentages are illustrative. The published Microsoft annual experiment count is empirical. Consult the linked sources when someone wants original wording or further reading.

## Talk brief

### How to choose the loop

The talk answers the title question one decision at a time. Look at the last hundred PR reviews and ask what a reviewer actually caught. A display fix can prove that the date on screen matches the billing schedule. Waiting several more hours for a person to read that PR adds time. A change that charges 240 customers earlier than they were told presents a different question. The reviewer’s job there is to notice the change in the promise and find someone with authority to resolve it.

Goldratt and Jeff Cox’s *The Goal* supplies the method. Follow a release until somebody actually uses it. Find the step limiting that flow and inspect the work waiting there. Repeat after the wait moves. Speeding up code generation can simply make the queue for review longer.

### What the Friday PR teaches

The first of the month falls on Saturday, when payments cannot run. Finance prefers the preceding Friday. Sam knows Finance arranged for the agreement to allow Friday. The customers’ reminder email says the charge will occur on the first. The choice is whether to take money before the date people were told. The agreement gives permission for Friday, while the email helps explain why Billing might choose Monday. The PR alone cannot settle which obligation takes priority.

An LLM judge can surface the unusual change before Maya sees it. Evaluate the routing on historical cases using only evidence available at the time. Count missed consequential findings separately from needless escalations. Then inspect the run itself. One reviewer might never retrieve the reminder. Another might read it and give greater weight to Finance’s preference. Those are different failures, though both recommend Friday. The calendar invite to score Maya and the model blind is a thought experiment. Maya and Sam both decline. The team has no measured human baseline for this decision.

Once Sam records how to resolve this conflict, a future run can use that decision. A new trade-off can still reach Sam. If the email is missing, changing what the model can retrieve addresses a different problem from changing the decision rule. For the compliance question, PCI DSS v4.0.1 §6.2.3 allows automated security code review of in-scope bespoke and custom software. SOC 2 CC8.1 calls for controlled changes, including testing and approval. The organization must also follow the controls it has committed to.

### What changes after review gets faster

If the model needs to understand Billing, Reminders, Accounts and deployment together, complexity can become the constraint. A narrow service boundary makes a rewrite affordable when a better model arrives. Check its contract with callers, its behavior on existing records, and whether the old version can read records the new version writes after rollback.

The Toronto decision tree ends at “Let’s update!” but begins with “Do we want it?” A transparent Billing rewrite and a redesigned billing screen can both pass a canary. Errors and latency tell the team about rollout health. Assign customers to cohorts as they enter Manage Billing and measure whether they finish changing the date. People who abandon the task still count. Microsoft’s 2018 paper reports over 10,000 experiments annually. The slide’s move to “a day” is hypothetical. The scarce resource becomes customers’ opportunity and willingness to try changes.

### What Port contributes

Port sponsored the session. The platform supplies shared context, catalog ownership, workflow and approval steps, and records for inspecting a run. The team designing a line decides when evidence suffices and who has authority when a new decision arises. In the Friday example, inspect the evidence that reached the reviewer, the question that reached Sam, and the time spent waiting. The closing exercise asks people to take one release, find its longest wait, and name the decision and evidence they would change.

### Sources

- [Session shownotes and sources](https://speaking.jbaru.ch/talks/reinvent-2026-dark-factory/)
- [Port’s software factory map](https://info.getport.io/hubfs/Software-factory-map.pdf)
- [Liquid Software, chapter 1](https://media.jfrog.com/wp-content/uploads/sites/7/2018/04/20120101/LSBookCh1.pdf#page=12)
- [The Goal](https://northriverpress.com/the-goal-30th-anniversary-edition/)
- [Microsoft’s 2018 ExP paper](https://www.microsoft.com/en-us/research/publication/the-anatomy-of-a-large-scale-experimentation-platform/)
