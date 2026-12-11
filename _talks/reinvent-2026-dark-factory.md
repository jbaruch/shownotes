---
layout: talk
---

# Dark Factory or Human in Every Loop: Building the Agentic SDLC in Between

**Conference:** AWS re:Invent 2026
**Date:** 2026-11-30
**Slides:** [View slides (37-page PDF)](https://drive.google.com/file/d/12WPvnlaJTI0c7Xk7ey6oMMMkCDZCKahb/preview)
**Video:** [View Video](https://www.youtube.com/watch?v=3Ff3XxV4KSE)

A presentation at AWS re:Invent 2026 (IND103-S, MGM Grand, Grand 117) in November 2026 in Las Vegas, USA by {{ site.speaker.display_name | default: site.speaker.name }}

## Abstract

Start with the last hundred pull request reviews. What did a person catch? A test can tell us whether the billing screen shows the scheduled date. When that date falls on a Saturday, who gets to decide whether we can take someone’s money on Friday? That distinction is where I’d start designing a software factory. Once the PR queue clears, follow the release all the way to the person who has to live with it.

## Resources

### The map from slide 33

Here’s the full-size map. Pick one line through it for your own team. Where does the agent get its context, what can it do, and where can someone see why it stopped? Zohar’s article explains what went into the map. [Download the software factory map (PDF)](https://info.getport.io/hubfs/Software-factory-map.pdf) · [Zohar Einy’s guide to choosing a factory stack](https://www.port.io/blog/how-to-choose-your-software-factory-stack)

### Where is the release waiting? · slides 6–9, 23, 36

In our example the display test passes at 9:20 and the PR is still waiting at 1:00. Making that test twice as fast buys us very little. Goldratt and Jeff Cox tell the factory-floor version in *The Goal*. The last of the five focusing steps explains why we come back to the question after the review queue clears. [The Goal, 30th anniversary edition](https://northriverpress.com/the-goal-30th-anniversary-edition/) · [Goldratt Research Labs’ guide to the five focusing steps](https://www.goldrattresearchlabs.com/introduction-to-toc/)

### Which PR deserves a person? · slides 10–22

Give the model the Friday PR as its author submitted it. Hide Maya’s comment and the eventual fix. Does it flag that customers could be charged early? Give it the display fix as well. Does it let that one through? Count missed catches and needless interruptions separately. Anthropic’s guide covers how to build and grade cases like these. [Anthropic’s guide to agent evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)

A router can give the workflow a small set of answers, such as “continue,” “ask Billing,” or “get more evidence.” These three implementations show how to put that choice into code. TypeSafe also explains why it calls Jev’s part a judgment. [TypeSafe’s Jev](https://typesafe.ai/blog/dont-call-it-a-decision-model) · [Cloudflare’s Clef](https://blog.cloudflare.com/clef-decision-models/) · [AWS’s experimental Strands Decider](https://aws.amazon.com/blogs/machine-learning/cut-generative-ai-costs-code-for-rules-models-for-judgment/)

When a reviewer picks Friday, open the record. Did it retrieve the email promising the 1st? If it did, how did it weigh that promise against the EULA? In *Lost in the Middle*, researchers moved the same relevant information to different positions in a long input and saw performance change. That gives us a concrete reason to test what happens after retrieval, too. [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

### What did the auditor actually ask for? · slide 14

PCI DSS v4.0.1 §6.2.3 covers pre-release security review of in-scope bespoke and custom software. Its applicability note allows manual review, automated review, or a combination. Section 6.2.3.1 adds conditions when manual reviews are used. Production-change approval is addressed separately in §6.5.1. [Read §6.2.3 and its applicability note (PDF)](https://treasurer.nebraska.gov/tm/pci-dss/documents/PCI-DSS-v4-0-1-SAQ-D-Merchant-Tyler.pdf#page=46) · [PCI SSC document library](https://www.pcisecuritystandards.org/document_library/)

For SOC 2, read CC8.1. It calls for controlled changes, including testing and approval. It specifies no GitHub reviewer count. If your control promises two reviewers, your auditor can ask for evidence of both. DORA’s research is a useful separate read on what happens to delivery when teams add an external approval queue. [AICPA Trust Services Criteria, CC8.1](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022) · [DORA on streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/)

### Could a better model replace just Billing? · slides 23–25

Parnas gives a practical way to find a service boundary. Pick a design decision likely to change and ask how many other modules would have to know. Then try the harder test from the talk. Deploy the new Billing, write a charge, roll back, and see whether the old Billing can read it. Amazon’s account of evolving readers and writers explains why a clean build can miss that failure. [David Parnas on decomposing systems into modules (PDF)](https://prl.khoury.northeastern.edu/img/p-tr-1971.pdf) · [Ensuring rollback safety during deployments (PDF)](https://d1.awsstatic.com/builderslibrary/pdfs/ensuring-rollback-safety-during-deployments.pdf)

### How much change can a customer absorb? · slides 3, 26–31, 37

In 2018, Fred Simon, Yoav Landman and I wrote, “We can’t ignore the way we humans absorb changes.” The next paragraph asks whether an improvement is worth what it costs users to adopt it. That’s the passage I’d read alongside the Toronto decision tree. Look for the diamond that asks “Do we want it?” [Read chapter 1, p. 10 (PDF)](https://media.jfrog.com/wp-content/uploads/sites/7/2018/04/20120101/LSBookCh1.pdf#page=12) · [Liquid Software](https://liquidsoftware.com/) · [Watch the DevOps Toronto talk (July 2020)](https://www.youtube.com/watch?v=ZH9A2XL7CRA)

For a Billing rewrite, watch errors and latency while a small cohort gets the new version. For a redesigned billing screen, assign people as they enter Manage Billing and count how many finish changing the date, including everyone who gives up in the denominator. The four percentages on slide 30 are illustrative. The ECS guide covers the rollout. Microsoft’s guide covers how to design the experiment. [Amazon ECS canary deployments](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/canary-deployment.html) · [Microsoft’s guide to designing a trustworthy experiment](https://www.microsoft.com/en-us/research/articles/patterns-of-trustworthy-experimentation-pre-experiment-stage/)

On stage I said that around 55 to 50% of product managers base their decisions on data. I had it backwards. The number comes from Deloitte’s 2019 research on insight-driven organizations, the same chart I use in Technical Enshittification: only 45% of organizations use analytics when they create or modify products and services. The other 55% are guessing, which is exactly why I’d rather let the experiment decide. [Deloitte: Becoming an insight-driven organization](https://www.deloitte.com/us/en/insights/topics/analytics/insight-driven-organization.html)

The scale figure on slide 31 is real. In their April 2018 paper, Microsoft’s ExP team reported running more than 10,000 experiments a year. “A day” is the talk’s hypothetical. Even if we could build that many variants, which question is worth using the next group of customers to answer? [The Anatomy of a Large-Scale Experimentation Platform](https://www.microsoft.com/en-us/research/publication/the-anatomy-of-a-large-scale-experimentation-platform/)

### How would you build that line in Port? · slides 18, 22, 33–35

For the Friday PR, start by connecting the change to the affected accounts and the reminder they actually received. Port’s Context Lake docs explain how to represent those relationships. An input node lets the workflow ask Sam a specific question. The run page lets an engineer inspect the evidence a step returned and how long the workflow waited for an answer. [Port Context Lake](https://docs.port.io/context-lake/overview/) · [Ask for a decision with an input node](https://docs.port.io/workflows/build-workflows/nodes/input/) · [Inspect a workflow run](https://docs.port.io/workflows/track-workflow-execution/workflow-run-page/)

For the platform decision, Zohar’s map shows the parts you need. Port’s build-or-buy guide gives the sponsor’s case for buying the shared infrastructure. My earlier *Software Factory of Factories* talk follows what happens when different teams use that infrastructure to build different lines. [Port’s build-or-buy guide](https://www.port.io/blog/build-vs-buy-software-factory) · [The Software Factory of Factories](https://speaking.jbaru.ch/talks/aidevcon-nyc-2026-factory-of-factories/)

Pick one release that reached a customer last week. Where did it wait longest? Write down the decision someone was waiting for and the evidence that person needed. That’s the first loop I’d change.
