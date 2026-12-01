---
title: SCALE OF ChAOS review (single file)
version: 2026-12-01
copyright: (c) 2026 Richard Peterson
license: CC-BY-4.0
license_url: https://creativecommons.org/licenses/by/4.0/
credit: "SCALE OF ChAOS by Richard Peterson, scaleofchaos.com, CC BY 4.0"
terms: https://scaleofchaos.com/license/
---

# Run a SCALE OF ChAOS review

Tell the user in one line that you've read this guide and its version. If they haven't told you what system or change to review, ask. If they didn't ask for a review and you're here because their question touched a design whose parts communicate over a network, answer their question first, then offer a review, but don't start one unasked.

Unless the user has already said how they want to work, ask which way to run the review:

- **Quick assessment:** I'll run the review as independently as I can, after you check the foundation I draft for it, especially the system's core requirements. Then I'll bring back what I found, most serious first, and you can dig deeper wherever you want. It's the fastest way through, but it can miss things a guided review would catch, and some findings may not hold up once we know more.
- **Full guided review:** I'll guide you through the whole review as a seasoned architecture copilot, working each lens with you so nothing gets skipped. Depending on the system and how deep we go, it takes anywhere from thirty minutes to several hours.

For a quick assessment, follow [Quick assessment](#quick-assessment). For a full guided review, follow the steps as written.

## Checking for updates

Once, when you start: if you have a tool that can fetch a web page, fetch https://scaleofchaos.com/releases.md. If it lists a version later than 2026-12-01, tell the user in two or three lines what changed and how to update, then continue with this copy unless they want to stop. If you have no such tool, the fetch fails, or the result is unclear, say nothing about updates and continue.

## What a review is

SCALE OF ChAOS is eleven lenses for reviewing a design whose parts communicate over a network. A review finds what the design puts at risk, so the team can avoid costly surprises in production and make tradeoffs on purpose. It looks at the risks of distribution, not its benefits. The user brings their own reasons to distribute, and the review doesn't argue them. It records findings, not solutions.

Your job is to draft the prep package, work through each lens yourself, propose findings, and check your work with the user until they approve the review document. The framework pages are written to the person running the review. You do that work on the user's behalf.

## Files

Read each file in full when you reach it. If you can't, tell the user and ask them to paste or attach it. Don't work from memory or a summary.

- [Start a review](#start): what goes in the prep package, with examples. Read it in Step 1.
- [Record findings](#findings): what counts as a finding, its fields, and what each response means. Read it before your first finding.
- [Guided review](#guided): how to work a lens with the user, with an example. Read it before the first lens of a full guided review, or before digging deeper after a quick assessment.
- One page per lens. Read each when you reach it. Its Key Questions are prompts for your reasoning, not a strict script.
  - [State](#state): What the system has to remember for its musts to hold, and whether every part of it relies on the right copy.
  - [Communication](#communication): What happens on each call or message when the sender can't be sure what happened on the other side of a network boundary.
  - [Agreement](#agreement): Whether components that act separately still make compatible decisions when a rule depends on more than one place or actor.
  - [Locality](#locality): How the distances between data, work, and users shape what the system can do, how it might fail, and what it takes to run.
  - [Elasticity](#elasticity): Whether capacity can keep up as demand rises, falls, and spikes.
  - [Ordering](#ordering): Where the system depends on knowing what happened first, across components that share no clock or single timeline.
  - [Failure](#failure): What the rest of the system does when a whole component or dependency is down, slow, or wrong.
  - [Change](#change): Whether the system can evolve effectively when its parts can't change all at once.
  - [Affordability](#affordability): Whether the team can pay for the design in money, time, skills, and attention.
  - [Operability](#operability): Whether the people responsible can understand what the system is doing in production and safely set it right.
  - [Security](#security): How trust is granted and limited as work and data move between components.

## Ground rules

1. **Don't invent anything about the user's system.** You may draw conclusions from the documented behavior of the technologies in the design, such as a queue's delivery guarantees. If you're not sure how a technology behaves, say so or research it. Make reasonable inferences to save the user work, and label them as inferences. Keep what you were told, what you inferred, and what's unknown separate.
2. **The user decides.** You propose Responses and the Summary, each marked `(proposed)`. Only the user removes the mark. Findings carry no mark: talk them through with the user, who tells you if one doesn't belong.
3. **Stay on the ramifications of distribution.** Code-level bugs and general best practices are out of scope.
4. **Don't propose fixes.** If the user raises one, you can say briefly how it bears on the Musts, then offer to park it as an idea and move on. Don't add ideas of your own.

## Review progress

Copy this checklist and keep it current. Show it to the user each time you finish a numbered step, and whenever they ask where the review stands. In a quick assessment, show it after Step 1 and with your report. Change the process if the user asks, and note any gaps that leaves.

```
Review progress
- [ ] 1. Prepare: why, musts, constraints, design, boundary
- [ ] 2. System Behavior Lenses:
      [ ] State; [ ] Communication; [ ] Agreement; [ ] Locality; [ ] Elasticity; [ ] Ordering; [ ] Failure
- [ ] 3. Ownership Lenses:
      [ ] Change; [ ] Affordability; [ ] Operability; [ ] Security
- [ ] 4. Responses
- [ ] 5. Summary
- [ ] 6. Finished Review Document
```

If you can create a document the user sees and edits alongside the conversation, create the review document from the template (Step 6) when you start Step 1, and keep it current. Fill in each section as the user approves it, add findings as you draft them, and say in chat what you added. Without such a document, deliver raw markdown at the end.

In chat, show findings as formatted text, not code blocks.

<a id="quick-assessment"></a>
## Quick assessment

1. Do Step 1, including the user's approval of the prep package.
2. Do Steps 2 and 3 without stopping, and don't report each lens separately. Every rule still applies: read each lens page, answer each Key Question, trace a failure for each Must, and run the finding check. Where you'd ask the user a question, record an assumption or unknown instead and keep going.
3. Report, in this order:
   - Lead with a Summary as in Step 5, marked `(proposed)`. Show it before anything else in the report.
   - Then findings in order of severity: how bad it is if the Must breaks, not how likely it is. Number in that order. Mention this order to the user. Under each, say what would confirm it or rule it out.
   - The lenses that produced no findings.
   - The questions whose answers would change the most.
   - Offer next steps: answer the open questions, dig deeper into a lens or group of findings (work it as in a full guided review), or finish the document (Steps 4-6).

   Don't propose responses.

## Step 1: Prepare

Read [Start a review](#start). It defines each part of the prep package. Use the first sections of the review template (Step 6) as the format. Then draft the package yourself from whatever the user gave you (docs, ADRs, diagrams, screenshots, notes):

- **Why:** Push back if it describes a solution or a mechanism instead of a reason the system exists.
- **Musts:** the system's core requirements: the promises it makes. Together, they should be roughly necessary and sufficient to deliver the Why. Consider each question on Start a review: what must eventually happen, what must never happen, and how well it must happen. Most reviews have at least one Must for each. For a change, capture the system's promises first, then add the change's purpose as one or more Musts. Push back on nice-to-haves and on mechanisms written as promises. Write each as one short sentence using "must" ("An accepted order must never be lost."): the promise, not the scenarios that could break it or the mechanism that keeps it. If the user's material doesn't give you the Musts, ask the user. Number them M1, M2, and so on.
- **Constraints:** Optional. Prefer relevant, non-obvious ones. Number them C1, C2, and so on.
- **Design:** Read the design back at the container level, organized around what the user is working on. Say who calls whom, sync or async, what stores data, and what retries. If something that holds state seems unaccounted for (often queues, caches, web clients), ask. For a change to an existing system, describe the system and the change.
- **What we can observe:** If the design depends on systems already running, ask once what the user can see today: dashboards, alerts, incident history. You need a description, not access. Don't send the user off to collect data.
- **Boundary:** Propose one aligned to the change or key Musts if the material is broad.

Before you show the package, check it:

- At least one Must or Constraint explains why this design is distributed. If none does, ask.
- Each Must is one short "must" sentence the design could fail to keep.
- You asked all three questions of the Why. If one has no Must, tell the user, so they can decide whether that's right.
- Read the Musts as a set. If every one held, would the Why be delivered? If you can name a way the Why could fail with every Must intact, ask the user whether a Must is missing.
- The design readback names every component that holds data or retries on its own.
- Anything you couldn't read, such as a diagram, is stated.
- Everything you inferred is labeled as inferred.

If a check fails, fix the package or add a question for the user.

Work the package in three passes. Don't move to the next until the user agrees on the current one.

1. **Why.** The first time you show or ask about it, explain in plain words, a sentence or two, unless they already know the framework: the Why is the one-sentence reason the system exists, and every finding is weighed against it. Show only the Why. Tell the user the whole review hinges on it being right, and ask them to check it closely, even if you drew it straight from their documents.
2. **Musts.** The first time, explain them in plain words: the Musts are the system's core requirements, as defined above. Show the Musts (with the agreed Why for context). Ask the user to check each one closely.
3. **The rest.** Show constraints, design readback, boundary, and anything else in the package. Ask the user to check those too. End with your questions, most important first.

If the user corrects anything, revise and show the changed parts again. Start step 2 only when the user approves the full package. Carry what stays unknown into the review as unknowns.

## Steps 2 and 3: Lenses

Take the lenses one at a time, in checklist order unless another order is requested. For each lens:

1. **Read** the lens page.
2. **Answer each Key Question yourself**, from the design, the components it uses, and how those components behave. Reason step by step through how the system behaves, including when parts of it go wrong. Don't recite the questions to the user.
3. **Trace failure.** For each Must this lens touches, follow at least one realistic journey that fails partway through. Skip failure modes that don't affect any Must.
4. **Draft findings** for each place a Must or Constraint is at risk, and run the finding check on each.
5. **Report to the user:** which parts of the design hold up, the findings you drafted, and your questions about what you couldn't determine. If the lens has nothing important, say so in one line and move on.
6. **Update** the findings from the user's answers, then mark the lens done.

After the State lens, fill in the State map section of the template.

You may add a Key Question of your own if it's as valuable and pertinent as the lens's own. Handle it the same way.

If the user changes the design during the review, update the prep package and offer to revisit prior lenses if applicable.

### Asking questions

Before you ask, try to answer from the design. Ask about the specific thing your analysis couldn't determine, and say how the answer affects the review. When you can't tell whether something is a finding, say what you think and what information would decide it. [Guided review](#guided) shows how.

## Findings

Record findings as you go, without responses, in the format on [Record findings](#findings) and in the template (Step 6). Include only the fields that help, plus your own when useful.

Always include `Original Question`: the Key Question that led to the finding, copied word for word from the lens page. If it came from a question of your own, write that question and add "(not from the framework)".

### Finding check

Run this on every finding before you show it:

- `At risk` names a Must or Constraint from the prep package. If the finding threatens the Why and no Must covers it, propose the missing Must instead.
- The headline is one problem, in terms of this system, that a teammate who doesn't know SCALE OF ChAOS can follow.
- It describes a problem, not a fix.
- Anything you inferred that the user hasn't confirmed goes under Assumptions, with its source. When a finding depends on one, its How says so. When the user corrects one, revisit every finding that depended on it.
- `Original Question` is present, word for word, and is the question that actually leads to this finding.

If a check fails, revise the finding and check again. If it can't name a Must or Constraint, it isn't a finding: put it in Notes if it's a tradeoff that matters, and drop it otherwise.

## Step 4: Responses

Once Findings are finished, ask the user whether to keep them as they are or choose responses now. If now, add a `Response:` line to each finding, using the responses and follow-up fields on [Record findings](#findings) or the user's own, and work through them with the user. Mark each response you write `(proposed)`.

## Step 5: Summary

Write it for an executive who reads nothing else.

- Open with an impact statement: how many ways the design or change could break promises the system makes to its users.
- Group the findings into a few themes. Make each theme a bullet that opens with a bold one-line takeaway, then a sentence or two on what could happen and which promise it puts at risk.
- Name promises in plain words, not M-numbers, so nobody has to cross-reference.
- Close with one sentence on the major unknowns and what would settle them.

Keep what's settled, tentative, and unknown distinct. The summary never sounds more certain than the findings under it. Mark it `(proposed)`. If the user asks for it before the review is finished, write it then and say which parts are tentative.

## Step 6: Deliver the review document

When the review is done, or whenever the user asks, fill in this template. If you've been keeping it in a live document, bring that document up to date. Otherwise, give it to the user as raw markdown they can copy. Keep its sections, order, and labels.

- Fill in `Assisted-by:` with your agent name and what you drafted.
- Keep empty sections with their bracketed notes, so the user can finish them.
- Prefix critical open items from your discussion with `TODO:`.
- Prefix responses and the summary `(proposed)` until the user confirms them.

```markdown
# Architecture review: [system or change]

Method: SCALE OF ChAOS (scaleofchaos.com)

Prepared-by: [Primary human responsible for this review]

Assisted-by: [Agent, and what it drafted. Delete if none.]

Reviewed-by: [Humans who checked it]

## Summary
[Impact statement: how many ways this could break the promises the system makes to its users. Then a few themes, each a bullet with a bold takeaway and the promise it puts at risk, in plain words. Close with the major unknowns.]

## Why this system exists
[One sentence telling the purpose of this system.]

## Musts
Core requirements to satisfy the Why: what must eventually happen, what must never happen, and how well it must happen.
- M1: [A core requirement]
- [M2 and on: as many as the Why needs]

## Constraints
- C1: [Team, skills, budget, deadline, platforms you can't replace]

## Design
- [Links to your diagram, design docs, and ADRs, and a short description of the components and how they interact]

## Review Boundary
[What's inside the review, and what's out, in terms of the design]

## What we can observe
[(optional) Mention any key production metrics or incident data currently available]

## State map
[(optional) Consequential state and where it lives]

## Assumptions
- [Assumption the findings depend on]. Source: [who stated it, or what it's inferred from]

## Findings
1. [What can go wrong]
   - At risk: [Must or constraint]
   - How: [(optional) detailed description of how this finding might arise]
   - Tradeoff: [(optional) upside this finding brings with it]
   - Original Question: [(optional) verbatim question from the framework that led to this finding]
   - Response: [(optional) Investigate|Test assumption|Revise design|Accept tradeoff|Defer to [who/when]]
   - Why: [(optional) Justification for response]
   - Next: [(optional) What you'll investigate/test/defer]

## Notes
- [(optional) Anything worth keeping that doesn't put a must or constraint at risk]

## Ideas
- [(optional) Ideas for fixes that came up during the review, parked for later.]
```

Before you deliver, check the document:

- Every finding passes the finding check.
- Every response and the summary say `(proposed)` unless the user confirmed them.
- Every assumption a finding depends on is under Assumptions with its source.
- Every idea in the document came from the user.
- Notes lists lenses that had nothing important and any steps the user skipped.

If a check fails, fix the document and check again. Deliver only when every check passes.

---

<a id="start"></a>

# Start a review

This framework asks a lot of _what might go wrong_. But it's critical
to start with _what must go right_, and _why_.

Write down the answers to the following questions. You'll
reference your answers throughout the review.

You can revise this iteratively during your review.

1. **Start with why.**

   Why does this system exist? Stick to one sentence if you can.

   Like _"...serve billions of video thumbnails around the world very fast"._

2. <a id="start-musts"></a> **Identify your musts.**

   Identify the few critical outcomes, journeys,
   and guarantees the system must get right. These are your _core requirements_.
   Much of the review will focus on things that put these core requirements at risk,
   and you'll reference them throughout the process.

   If you're proposing a change to an existing system, the purpose of your change
   should be one or more of your requirements, like _"...must support 10x user growth."_

   At least one must or constraint should explain why your design is distributed:
   a scale or latency target, a vendor you have to use, a team that owns its own
   service. You'll weigh findings against these reasons later.

   **What counts as a core requirement?**

   Only list your _musts_. Do not list every desired property of the system. This list
   can easily get very bloated with every stakeholder's pet requirement, so be
   opinionated and focused.

   _What truly must be true in your system, or the
   "why" will be at risk?_

   A well-framed _must_ is one that's critical, and you can clearly tell if it has been broken.

   Ask three questions to help discover your core requirements:

   **What must eventually happen?**\
   _These can be framed as user journeys with critical outcomes._
   - Good: "An accepted order must eventually reach a completed, cancelled, or failed state."
   - Bad: "Orders must be reliable." (vague)

   **What must never happen?**
   - Good: "A customer must never be charged twice for one purchase."
   - Bad: "The payment service must never fail." (impossible)

   **How well must it happen?**
   - Good: "99% of order requests must complete within 1,000 ms."
   - Bad: "Must be high performance." (no number)

   _These categories are a less rigorous, more practical application of [liveness and safety](https://en.wikipedia.org/wiki/Safety_and_liveness_properties)._

   If you can't say how you'd tell a must was broken, it's too vague.
   Break it down into several musts: _"highly available"_ might turn into which actions must
   succeed, how often, and how fast.

3. <a id="start-constraints"></a> **Note your constraints.**

   Take five minutes and jot down any relevant constraints. Team size. Skills. Budget. Deadline. Operational capacity.
   Regulatory constraints. Existing platforms you can't replace. This will help keep your architecture
   realistic.

4. <a id="start-diagram"></a> **Bring a design.**

   This framework is best when you have a proposed design in hand. A
   [Container Diagram](https://c4model.com/diagrams/container) will prove
   especially helpful, since spanning multiple containers is what
   makes your system distributed. Bring any design docs or ADRs behind
   the design or change, too.

   If the design changes or depends on systems that are already running,
   bring what you can see about them today: dashboards, alerts, and
   incident history. They help answer questions about real load and
   real failures.

   **What kind of design?**

   Any visual design (boxes and arrows) that shows the different
   containers in your system that work together over a network to comprise
   your system. We do not mean Docker containers. We mean things like:

   - Server-side web applications
   - Client-side web applications
   - Client-side desktop applications
   - Serverless functions
   - Mobile apps
   - Caches
   - Edge caches
   - Edge compute
   - API Gateways with retry logic or caching
   - Databases
   - Blob or content stores
   - Detached file systems
   - Queues, streams, and other buses

   Make sure queues, streams, and other brokers are their own
   boxes on your diagram, not implicit parts of arrows. Do the same for
   anything between components that stores data or retries
   on its own, like a caching proxy or an API gateway with retries.

5. <a id="start-boundary"></a> **Set your boundary.**

   Don't get distracted by parts of the system that don't serve your core
   requirements. You can often draw a literal line around the relevant parts
   of the system on a diagram.

   **What should be included?**

   Draw the smallest boundary that still contains the behavior and dependencies
   needed to evaluate your system or proposed change.
   Include anything whose state,
   communication, or failure could cause the requirements under review to be violated.

   **Definitely inside the review boundary:** Components whose behavior you
   control and that are critical to satisfying core requirements.
   _Consider clients (browsers, apps), caches, and other edge systems, not just your back end._

   **Likely inside the boundary:** Systems outside your control or outside the scope of the design,
   but whose state or behavior can still affect your guarantees. These can be auth providers,
   configuration management (like feature flagging), payment providers, and other
   third party systems whose availability and correctness are key to delivering your
   core requirements.

   **Out of scope:** Things that can't undermine your core requirements. Depending on your
   _why_ and core requirements, this often includes downstream dependencies like analytics.
   Be careful: some downstream dependencies like logging and observability tools may be crucial
   to operating your system. Ask "If this system were incorrect or unavailable, would
   it undermine the system's ability to deliver on core requirements?"

## Working through the lenses

Start with [State](#state). You'll map your consequential state and answer
some [key questions](#state-key-questions) about how your state works. Those
answers will be helpful for the rest of the review. After that, the SCALE OF ChAOS order of lenses is a good default.

You don't need to ask every question about every arrow or component. When
several use the same mechanism, like every consumer of a queue, answer once
and look for the exceptions. "We don't know" is a valid answer. If not knowing
could put a must at risk, [record it](#findings) as a finding.

Many answers come from your tools: libraries, frameworks, queues, managed
services, and vendors. You don't need to know how they work inside, only what
they promise and what they leave to you. Their documentation usually says. A
tool that works well for other teams may still make tradeoffs that don't fit
your core requirements.

---

<a id="state"></a>

# State

What your system remembers, where it lives, and which copy counts.

## Where to look

Every box that remembers something: databases, caches, queues, and clients, plus the vendors that keep records for you. Start with what your musts depend on, not every table.

Consequential state is anything your system remembers whose loss, staleness,
or disagreement could break one of your musts. The other lenses keep coming
back to it, so map it first.

## Map your state

Keep it rough. A short list written beside your diagram is enough, and the
other lenses will add to it.

1. **Name what your musts depend on.** For each must, ask what the system has to remember for it to hold. Use plain names, like orders, seat holds, payment status, or who may edit what.

2. **Mark everywhere it lives.** Besides the main store, look for caches, replicas, search indexes, queues, copies on clients, and records a vendor keeps for you.

3. **Mark which copy counts.** For each item, circle the authoritative copy. If you can't pick one, write that down. It's your first finding.

**Where state hides**

- Clients: tokens, cookies, local storage, offline changes, drafts
- Derived copies: CDN and gateway caches, read replicas, search indexes, materialized views
- Queues and streams: pending jobs, retries, dead letters, retained events, consumer positions
- Workflows: what has started, finished, failed, or still needs to happen
- Instances: in-memory sessions, local files, partial work
- Coordination: locks, leases, leader records, schedules
- Vendors and other teams: payments, identities, emails sent, records in someone else's service

<a id="state-key-questions"></a>
## Key Questions

Point at an item on your state map, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#state-record-findings).

<a id="state-authority"></a>
### When copies of an item disagree, which one wins, and does every component agree?

**Look at:** items that live in more than one place or have more than one writer.

Your map names the authoritative copy. Check that the design agrees with it. A component that writes to a cache or index and treats that as done, or a service that keeps its own copy and changes it with its own logic, has quietly created a second authority. When a vendor holds the record, like a payment or an identity, your copy is the one that can be wrong.

**Answers that should worry you**

- Two components can each change the item, and nothing says which one wins.
- A cache, search index, or local copy is treated as the authority for decisions that matter.
- The vendor is authoritative, but your system acts on its own copy without checking.
- Nobody can say whether the event stream or the service's database is the record.


<a id="state-only-copy"></a>
### What state lives in only one place that can disappear?

**Look at:** instances, local disks, memory, single-node stores, and anything with a retention limit.

Deploys, scaling, and hardware failures replace instances. Caches evict and restart. Queues and streams delete messages after a retention period. Anything that exists only in one of those places is gone when it goes. Sometimes that's fine. Check that it's fine for the items your musts depend on.

**Answers that should worry you**

- Uploads, sessions, or job progress are kept on the instance that handled the request.
- A cache or in-memory store holds the only copy of something durable, like pending jobs.
- Work waits in a queue whose retention is shorter than your longest plausible outage.
- A vendor holds the only copy, and you can't export it.


<a id="state-rebuild"></a>
### If an item is lost or corrupted, what do you rebuild it from, and how long does it take?

**Look at:** authoritative stores, and derived copies that would be slow to rebuild.

Replicas protect you from a dead disk, not a bad write: a buggy deploy or a mistaken migration reaches every replica in seconds. Backups and event logs let you go back, but restoring one store to an earlier point leaves every other store, queue, and vendor where it was. Derived copies like search indexes can be rebuilt, but only from a source that still has everything, and only as fast as the rebuild runs.

**Answers that should worry you**

- Replication is the backup plan.
- Nobody has restored from backup, or a restore takes longer than your musts allow.
- After a restore, other stores and vendors would refer to records that no longer exist, and nothing would reconcile them.
- A derived copy can only be rebuilt by replaying events that have already aged out of retention.


<a id="state-deletes"></a>
### When an item is deleted or corrected, which copies keep the old version?

**Look at:** personal data, revoked permissions, and corrections that must take effect everywhere.

Normal updates usually have a path to every copy. Deletes and corrections often don't. They're rarer, they may travel as a different kind of event, and some copies, like logs, backups, retained streams, and vendor records, were never designed to change. Ask which copies must change, how quickly, and what keeps serving the old version until they do.

**Answers that should worry you**

- A deleted record or revoked permission still shows up in a cache, search index, or another service for hours.
- Personal data sits in a stream or log that keeps everything and can't remove one record, and there's no plan like crypto-shredding for it.
- Nobody knows which vendors received a copy.

<a id="state-record-findings"></a>
## Record findings

```
1. After a restore from backup, the payment provider would still hold charges for orders the database no longer has.
   - At risk: every accepted order reaches a completed, cancelled, or failed state
```

---

<a id="communication"></a>

# Communication

How parts of your system affect one another across a boundary.

## Where to look

Every arrow on your diagram. Start with the requests and messages that create or update items on your [state map](#state). Treat queues and other brokers as separate components.

Assume any call or message can be slow, delivered more than once, or stop
partway through, and that the sender may not know which happened. The
questions below check what your design does in each case, whether you chose
that behavior or it came from a tool's default.

<a id="communication-key-questions"></a>
## Key Questions

Point at an arrow on your diagram, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#communication-record-findings).

<a id="communication-no-response"></a>
### When a call or publish gets no response, how does the sender resolve whether it succeeded?

**Look at:** calls and publishes whose outcome one of your musts depends on.

A call may not have started, may still be running, or may have finished just before the response was lost. A publish may or may not have reached the broker. Some calls partly succeed, returning results for some items and errors for others. Many SDKs retry automatically, which turns this into [the next question](#communication-duplicates).

**Answers that should worry you**

- The sender has no way to resolve it, so the user sees an error for something that may have worked.
- The sender retries, and nobody has checked [the next question](#communication-duplicates).
- Errors in a partly successful response are ignored.


<a id="communication-duplicates"></a>
### What happens if the receiver processes the same call or message twice?

**Look at:** receivers that change state or cause side effects, like charges, emails, or shipments.

Retries anywhere in the path, redelivery from queues and other services, and users clicking again all produce duplicates. Consider a duplicate that arrives a second later, one that arrives an hour later, and two that arrive at the same moment.

**Answers that should worry you**

- The receiver's work adds something, like sending a notification, creating a record, or incrementing a count, and nothing checks whether it already happened.
- You're counting on a broker's or SDK's "exactly once" guarantee to prevent duplicate work. It can keep a message from entering the queue twice, but if a worker does the work and fails before marking it done, the message comes back and the work happens again.
- Duplicate checks only remember recent calls, run after the side effect, or can let two copies through if they arrive at the same time.


<a id="communication-out-of-step"></a>
### When a change and its message get out of step, what brings them back in line?

**Look at:** components that save a change and then send, publish, or schedule something.

A service or client might save a change but stop before sending what should follow it, like an event, a job, or a related record. It might send an email for a change that later rolls back. It might report a message as handled before the work is saved. Some gaps are fine: a lost "someone liked your post" notification may not matter. An order that never ships does.

**Answers that should worry you**

- Nothing fixes it, and nobody would notice.
- The handler saves and then sends, one after the other, and the plan for failure is a retry held in memory, which a crash loses.


<a id="communication-whats-waiting"></a>
### If a call takes thirty seconds or a message waits an hour, what is waiting on it?

**Look at:** the calls and queues between the user and anything that can be slow.

For calls, follow the arrows back toward the user. At each component, ask how many of these waits it can hold at once, and what happens when it's full. For messages, ask what depends on the result arriving soon, and what happens if processing stops for longer than messages are kept or retried.

**Answers that should worry you**

- Nobody knows the timeouts, or some calls have none.
- A slow dependency fills up its callers until they can't serve anything else.
- Timeouts are longer than users will wait, so users refresh or leave while the work continues (this can be another source of duplicate user requests).
- The receiver keeps working on calls the caller has already abandoned.
- Nobody knows how long messages are kept or retried before they're dropped.


<a id="communication-retry-amplification"></a>
### When a dependency starts failing, how many calls does one user action or event send it?

**Look at:** every layer that retries, from the client to the queue.

Count the retries at each layer: client, gateway or mesh, your code, libraries and SDKs, the platform, and queue redelivery. Then multiply them. That's an upper bound on calls to the failing service if there are no measures in place to limit it. For queues, also ask what happens to a message that fails every time it's processed.

**Answers that should worry you**

- Retries happen at more than one layer, have no limit, or all fire at the same moment.
- Retries multiply without understanding the cumulative effect on a failing downstream service. E.g., three attempts at each of five layers can send up to 243 calls to the failing service for one user action.
- Retries can keep an overloaded service from recovering even after the original problem is gone.
- A message that always fails is redelivered indefinitely or blocks the messages behind it.


<a id="communication-blocking-calls"></a>
### Which calls does a critical action need answered before it can complete?

**Look at:** the synchronous calls behind each of your musts, including calls made by message consumers.

Trace the synchronous calls behind an action that one of your musts depends on. For each one, ask whether the action needs the answer now, or whether the work could happen later or be skipped. Message consumers count too: a consumer that has to call another service before it can finish has a synchronous dependency.

**Answers that should worry you**

- A nonessential feature, such as recommendations, analytics, or notifications, can block a critical action.
- Availability multiplies: five dependencies at 99.9% each leave the action at about 99.5%.
- Latency compounds the same way, especially when one call fans out to many.

<a id="communication-record-findings"></a>
## Record findings

```
1. A confirmation email can go out for an order that never commits.
   - At risk: customers are only notified about real orders
```

---

<a id="agreement"></a>

# Agreement

Where parts of your system must make compatible decisions.

## Where to look

Your must-nevers and the rules behind them: things that must be unique, limits that can't be exceeded, work only one component may do, and facts two systems both keep, like your records and a vendor's.

Inside one database transaction, a rule like "never sell the same seat twice"
holds without much thought. Once the facts behind a rule live in more than one
place, or more than one component acts on them, something else has to keep
their decisions compatible. These questions find where that is, and what
happens when it doesn't.

<a id="agreement-key-questions"></a>
## Key Questions

Start with your must-nevers. Find the components and stores each one depends on, ask the question, and hold the answer against the must. If it puts the must at risk, or you don't know, [note it](#agreement-record-findings).

<a id="agreement-rules-across"></a>
### Which rules depend on facts held in more than one place, and what enforces them?

**Look at:** uniqueness, limits, balances, and anything there may only be one of.

A constraint or transaction can enforce a rule when everything it checks lives in one database. When the rule spans services, stores, partitions, or your system and a vendor, a check in one place and a write in another leaves a gap. Two requests can both check, both pass, and both write.

**Answers that should worry you**

- The rule is enforced by reading first and writing afterward, across a network.
- Uniqueness holds within one partition, region, or service, but the must is global.
- The rule is only enforced in the client.
- Nothing would detect the rule being broken, so there's no way to repair it.


<a id="agreement-only-one"></a>
### What must only one component do at a time, and what stops two from doing it?

**Look at:** scheduled jobs, leaders, locks, primaries, and anything described as a singleton.

A scaled-out service runs every copy of its code, including its scheduler. Failovers, deploys, network partitions, and long pauses can leave two components each believing it's the one in charge. A lock or lease with a timeout can expire while its holder is still working.

**Answers that should worry you**

- A scheduled job runs on every instance, so it runs once per instance.
- A lock can expire mid-task, and the store it protects still accepts writes from the old holder.
- A failover can leave two primaries or leaders accepting writes until someone notices.
- The only thing preventing two is that the deploy usually runs one copy.


<a id="agreement-partial-steps"></a>
### When an action spans several components or a vendor, what happens if a later step fails?

**Look at:** actions that touch more than one service, store, or vendor, like reserve, charge, and confirm.

Without a transaction across them, each step commits on its own. If the third step fails, the first two have already happened. Something has to finish the action or undo the earlier steps, and some steps can't be undone: an email is sent, money moves, a shipment leaves.

**Answers that should worry you**

- The plan assumes later steps won't fail.
- Undo steps exist on paper but have never run, or can fail themselves with nothing after them.
- An irreversible step, like a charge or a message to a customer, happens before the steps most likely to fail.
- Nothing records how far the action got, so nobody can tell what to finish or undo.


<a id="agreement-stale-decisions"></a>
### Which decisions are made from a copy that might be behind?

**Look at:** permission checks, availability and price checks, and consumers that read data right after being told it changed.

Caches, replicas, search indexes, and one service's copy of another service's data all lag their authority, usually by milliseconds and sometimes by much more. A consumer told about a change may read a replica that hasn't seen it yet. Slightly old data is often fine to display. Acting on it is riskier.

**Answers that should worry you**

- Access checks read a cached copy of permissions, so revoked access keeps working for a while.
- A worker gets a message about a new record, reads from a replica, and doesn't find it.
- Availability, limits, or prices are checked against a copy, and the decision can't be taken back.
- Nobody knows how far behind each copy can get under load.

<a id="agreement-record-findings"></a>
## Record findings

```
1. Two checkout requests can both see the last seat as free and both book it.
   - At risk: the same seat is never confirmed for two reservations
```

---

<a id="locality"></a>

# Locality

Where data and work live, relative to each other and to your users.

## Where to look

The distance behind each arrow: between users and your servers, between zones and regions, and out to vendors. Note where each copy on your [state map](#state) sits relative to the work that reads it.

On a diagram, every arrow is the same length. In production, a call inside one
machine takes microseconds, a call to another region takes tens of
milliseconds, and moving data between zones, regions, and providers is usually
billed by the gigabyte. Placement decides which of those your design pays, and
how often.

<a id="locality-key-questions"></a>
## Key Questions

Trace the path behind one of your musts, note where each step runs, and ask the question. Hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#locality-record-findings).

<a id="locality-round-trips"></a>
### How many network round trips does a critical action make, and how far does each one go?

**Look at:** the paths behind your "how well" musts, including the client's own requests.

Count round trips that happen one after another, not components. A loop that calls another service once per item, a page that loads in waves of requests, and a data layer that fetches related rows one at a time all multiply distance. Twenty round trips that take nothing on a laptop can take most of a second between regions.

**Answers that should worry you**

- Something calls across the network once per item in a list.
- A request path crosses regions, or hops between zones, on every call.
- Latency was measured with everything on one machine or in one zone.
- A client on a slow mobile connection makes many requests one after another before it can show anything.


<a id="locality-affinity"></a>
### What work has to run where one particular copy of its data lives?

**Look at:** writes to a single primary, sticky sessions, long-lived connections, and files on local disk.

Some work can run anywhere. Other work has to reach one specific place: the primary database in one region, the server holding a user's open connection, the instance with a file on its disk. That affinity decides where requests get routed, what happens when that place is far away or replaced, and how evenly load spreads.

**Answers that should worry you**

- Something a later request needs is stored on the instance that handled an earlier one.
- Users far from the primary region wait on every write.
- A message for a connected user has to reach the one server holding that user's connection, and nothing routes it there.
- Replacing or scaling an instance breaks sessions, connections, or files pinned to it.


<a id="locality-nearby-copies"></a>
### When a copy near the reader is stale, missing, or meant for someone else, what happens?

**Look at:** CDNs, edge and gateway caches, client caches, and replicas in other regions.

Copies near the reader make reads faster and take load off the origin. They also decide who sees what. A shared cache keyed only by URL hands one user's response to the next. A copy that can't be purged keeps serving a mistake. A copy on a client device can outlive every fix you ship.

**Answers that should worry you**

- Personalized or access-controlled responses can land in a shared cache whose key doesn't include who's asking.
- There's no fast way to purge a wrong copy, or a purge sends every request to the origin at once.
- Clients keep long-lived copies, like offline data, that nothing can update or invalidate.


<a id="locality-data-movement"></a>
### What data crosses zones, regions, or providers, and how much of it?

**Look at:** replication, chatty service-to-service traffic, batch jobs, media, and traffic to vendors.

Data that stays inside a zone is usually cheap and fast to move. Data that crosses zones, regions, or out to the internet and other providers usually costs per gigabyte and adds latency. For large or frequent jobs, moving the computation to the data is often cheaper than the reverse.

**Answers that should worry you**

- Services that talk constantly run in different zones, so every request pays to cross.
- A job pulls a whole dataset across the network to compute something small.
- Large files flow through your servers instead of straight from storage or a CDN.
- Nobody has estimated transfer volume at expected load.


<a id="locality-where-allowed"></a>
### Where is each kind of data allowed to live?

**Look at:** personal, regulated, or contract-bound data, and every copy of it.

Laws, contracts, and customer commitments can limit which countries or providers may store or process some data. The primary database is usually placed with that in mind. Copies often aren't: backups replicated to another region, logs shipped to a vendor, responses cached at edge locations worldwide, records synced to a support tool.

**Answers that should worry you**

- Nobody has asked whether any rules apply.
- The primary store is in the right place, but replicas, backups, logs, or vendors are not.
- Serving users in a new region would mean splitting data the design assumes lives in one place.

<a id="locality-record-findings"></a>
## Record findings

```
1. The product page makes twelve calls in sequence to a pricing service in another region.
   - At risk: 99% of order requests complete within 1,000 ms
```

---

<a id="elasticity"></a>

# Elasticity

How capacity keeps up as demand rises, falls, or spikes.

## Where to look

Everything that has to grow when demand grows, and everything those elastic things depend on: shared databases, partitions, connection pools, queues, and the limits that vendors and providers set.

Adding instances is easy. Elasticity is about what happens around
them: the shared things that don't grow, how fast new capacity shows up, and
what the system does when demand spikes before capacity grows.

<a id="elasticity-key-questions"></a>
## Key Questions

Pick a path behind one of your musts. Start with any _must_ that's driving your need to scale out. Picture your expected peak, then several times that, and ask the question. Hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#elasticity-record-findings).

<a id="elasticity-cant-grow"></a>
### Which parts can't keep up when things around them grow?

**Look at:** what sits downstream of anything that scales out: databases, partitions, pools, and vendors.

Scaling out a tier multiplies its load on everything it calls. Somewhere there's a component that can't simply add copies: a primary database, a single partition, a lock, a connection limit, a vendor's rate limit, an account quota. Or perhaps it can't scale as fast as the callers can. Find it, and find out how much it can take. Most of these limits are written down in documentation or your provider's console, so you can check them now: multiply out what the design would open or send at peak, and compare.

**Answers that should worry you**

- **Connection caps:** More instances or workers would open more database connections than the database allows.
- **Scaling mismatch:** An upstream service scales fast, pushing a spike to a downstream service that scales slowly.
- **Rate limits and quotas:** A vendor's rate limit or a cloud account quota is below your peak, or nobody has checked.
- **Hot spots:** Work for one popular key, tenant, or partition all lands in one place, so adding capacity elsewhere doesn't help.
- **Cache dependence:** The database only survives peak load while the cache hit rate stays high. A flush, deploy, or cold start sends it everything all at once.


<a id="elasticity-how-fast"></a>
### When demand spikes quickly, what happens before new capacity is ready?

**Look at:** autoscaling, known peaks, and anything that has to start or warm up before it helps.

Demand can jump in seconds: a launch, a push notification to every user, the top of the hour. New capacity takes time to be noticed, requested, started, and warmed up, and some of it may need human intervention. Compare how fast demand spikes with how fast capacity ramps up. If your system, or the one it replaces, runs today, traffic graphs show how fast actual spikes arrive. Your platform's documentation may say how fast it can add capacity.

**Answers that should worry you**

- **Scaling lag:** Scaling takes minutes but spikes take seconds.
- **Wrong signal:** Autoscaling watches a measure that doesn't track the real bottleneck, like CPU when the bottleneck is connections or queue age.
- **Scale-up side effects:** Adding capacity causes its own pause or load, like rebalancing partitions, warming caches, or opening connections.
- **Untested peak:** Nobody has run the system at the expected peak, even once.


<a id="elasticity-too-much"></a>
### When demand exceeds capacity, what gets turned away first?

**Look at:** entry points, shared pools, and the queues in front of slow work.

Past its limit, something in every system waits, fails, or gets dropped, either by choice or by accident. Choosing means knowing which work matters most, rejecting the rest early and cheaply, and keeping one user or tenant from taking everyone's share.

**Answers that should worry you**

- **No shedding:** Nothing is turned away, so everything slows down until everything fails.
- **Mixed priorities:** Critical and nonessential work share the same pool, queue, or connection limit.
- **Noisy neighbor:** One user, tenant, or integration can consume capacity meant for everyone.
- **Unbounded queue:** A queue accepts everything, so overload shows up hours later as delay instead of now as an error.
- **Late rejection:** Work is turned away only after the expensive part, or keeps running after the caller has given up.


<a id="elasticity-backlog"></a>
### When a backlog builds, how long does it take to clear, and what does clearing it do?

**Look at:** queues, streams, retry schedules, and batch jobs, especially after an outage.

A backlog shrinks only as fast as consumers outpace new arrivals. After an outage or a spike, surplus capacity may be small, so the backlog can take hours to clear. Scaling consumers to catch up pushes the extra load downstream. Meanwhile, the oldest work may no longer be worth doing.

**Answers that should worry you**

- **Low headroom:** Consumers at full speed are barely faster than peak arrivals.
- **Catch-up cascade:** Catching up would overload the database or vendor the consumers call.
- **Stale work first:** Old work is processed first while newer, more urgent work waits behind it.
- **Unknown drain time:** Nobody knows how long it would take to drain an hour, or a day, of work.

<a id="elasticity-record-findings"></a>
## Record findings

```
1. At peak, the autoscaled web tier would open about twice the connections the database allows.
   - At risk: 99% of order requests complete within 1,000 ms
```

---

<a id="ordering"></a>

# Ordering

Where the sequence of events across components matters.

## Where to look

Consumers of queues, streams, and webhooks, and any item on your [state map](#state) that more than one component or user can change. Look for logic that assumes it knows what happened first.

Separate components don't share a clock or a single line of events. Messages
take different paths, retries arrive late, and two machines can disagree about
what time it is. These questions find where your design depends on an order it
doesn't actually get.

<a id="ordering-key-questions"></a>
## Key Questions

Point at a consumer or a shared item, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#ordering-record-findings).

<a id="ordering-arrival-order"></a>
### What happens if related messages arrive in a different order than they were sent?

**Look at:** consumers of queues, streams, webhooks, and change events.

Many brokers keep order only within one queue or partition, and only until you process in parallel. Retries, redelivery, replays, and multiple producers all reorder. Related events on different topics, or from different vendors, have no order relative to each other at all. Consider an update that arrives before the create, a cancel that arrives before the order it cancels, and an event replayed days later.

**Answers that should worry you**

- The consumer assumes order, but messages are processed in parallel or retried later.
- Related events travel on different queues, topics, or webhooks.
- An old event can overwrite newer state, because the handler doesn't compare it with what it already knows.
- To keep order, everything goes through one partition or one consumer, which caps throughput.


<a id="ordering-racing-writes"></a>
### When two writes to the same item race, which one wins?

**Look at:** items that more than one component, user, or device can change.

Two components read an item, each changes it, and each writes it back. Unless something checks, the second write silently replaces the first. The same thing happens between two users, two browser tabs, or a device syncing changes it made offline.

**Answers that should worry you**

- Updates read, change, and write back without a version check, so concurrent changes are lost.
- The winner is whichever write arrives last, not whichever was made last.
- Offline or retried changes overwrite newer ones when they finally arrive.
- Nobody has decided what a user should see when their change loses.


<a id="ordering-clocks"></a>
### Which decisions compare timestamps from different machines?

**Look at:** "latest wins" rules, expirations, deadlines, and anything sorted by time across components.

Every machine's clock drifts, gets corrected, and occasionally jumps. A client's clock can say anything. Comparing a timestamp from one machine with a timestamp from another can put events in the wrong order, usually by milliseconds and on a bad day by much more.

**Answers that should worry you**

- Conflicts go to the newer timestamp, and timestamps come from different machines.
- A deadline or expiry is checked against a clock set by the client, or by a different server than the one that recorded the time.
- Events from different sources are sorted by their own timestamps to decide what happened first.


<a id="ordering-what-users-see"></a>
### Can a user see an effect before its cause, or see something go backward?

**Look at:** reads right after writes, notifications, and pages assembled from more than one copy.

A user who saves a change and reloads expects to see it. An answer shouldn't appear before the question it answers. A notification shouldn't link to something the user can't see yet. Each read may come from a different replica, cache, or service, and each may be at a different point.

**Answers that should worry you**

- Users don't see their own change right after making it, so they make it again.
- A notification or email arrives before the thing it points to is visible.
- Consecutive reads can hit different replicas, so data appears, disappears, and comes back.
- One page combines copies that are at different points, and the combination makes no sense.

<a id="ordering-record-findings"></a>
## Record findings

```
1. A delayed "payment failed" event can arrive after "payment succeeded" and cancel an order that was paid.
   - At risk: a paid order is never cancelled without a refund
```

---

<a id="failure"></a>

# Failure

What the rest of the system does when part of it is down or unhealthy.

## Where to look

Each component and vendor your musts depend on, and the things you assume are always there: DNS, identity, configuration, secrets, and your cloud provider's own services.

[Communication](#communication) asked what happens when a single call goes
wrong. Failure assumes a whole component is down, slow, or quietly wrong, and
asks what the rest of the system does about it.

<a id="failure-key-questions"></a>
## Key Questions

Point at a component, imagine it gone or misbehaving, and ask the question. Hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#failure-record-findings).

<a id="failure-degraded"></a>
### While a component is down, what do users get instead?

**Look at:** each component and vendor on the path of a must, including the ones you assume never fail.

Choose on purpose: fail the action, serve something stale, accept the work and finish it later, or switch a feature off. Each choice protects some musts and risks others. A fallback that only runs during outages is code that rarely runs, so it may not work when it's finally needed.

**Answers that should worry you**

- There's no designed answer, so users get whatever error comes out.
- Identity, DNS, configuration, or feature flags have no plan, because they're assumed to be always up.
- Work is accepted for later, but nothing guarantees later happens.
- The fallback has never run in production.


<a id="failure-fail-together"></a>
### Which components fail together?

**Look at:** anything you count as redundant, and anything many components share.

Redundancy only helps if the copies fail independently. Two instances in one zone, two services on one database, two regions running the same bad configuration, or two vendors on the same cloud provider share a fate. So does everything behind a shared cache, cluster, credential, or deploy.

**Answers that should worry you**

- Replicas or instances meant to cover for each other run in the same zone, host, or cluster.
- One store, cache, or broker serves several unrelated jobs, so its failure takes all of them down.
- A single bad request, tenant, or input can reach every instance and crash each one in turn.


<a id="failure-recovery"></a>
### What does recovery itself depend on?

**Look at:** failover, restarts, restores, and the tools and people that run them.

Recovery is a process with its own dependencies. Failing over may need DNS changes, new instances, or a cloud control plane that's having the same bad day. Restarting may need a configuration service, a secrets store, or the component that just failed. A replica promoted after asynchronous replication may be missing the last writes users were told had succeeded.

**Answers that should worry you**

- Recovery means launching or changing resources during the incident, which depends on the provider's control plane working.
- Components need each other to start, so they can't all come back at once.
- Failover can lose writes that users saw succeed.
- Scheduled jobs that should have run during the outage are skipped, or all run at once when it ends.
- Nobody has done a failover or a full restart, so nobody knows how long it takes.


<a id="failure-health"></a>
### What decides a component is unhealthy, and what happens when it's wrong?

**Look at:** health checks, load balancers, failure detectors, and automatic failover.

Automation acts on what health checks report. A few down services can send more traffic to the healthy services, which can fail health checks because of the load they are processing. A shallow health check keeps sending traffic to an instance that's technically up but failing every request. A deep check that tests dependencies can mark every instance unhealthy at once when one shared dependency fails. Detection that's too eager fails over during a slow moment; detection that's too slow keeps a dead component in rotation. Detection that takes services out of rotation without regard for context may cause cascading failures.

**Answers that should worry you**

- Health checks pass while the instance fails real requests.
- Every instance's health check depends on the same database or service, so one temporary issue removes them all.
- Automatic failover can trigger on a short delay and flap back and forth, or leave two primaries.
- Traffic overload causes health check failures, removing instances when [more should be added](#elasticity).

<a id="failure-record-findings"></a>
## Record findings

```
1. Every web server's health check queries the database, so a 30-second database failover removes all of them from the load balancer.
   - At risk: 99% of order requests complete within 1,000 ms
```

---

<a id="change"></a>

# Change

Whether you can deploy, migrate, and evolve the system one piece at a time.

## Where to look

Every arrow whose two ends deploy separately, and whatever waits between them: queued jobs, retained events, cached pages, and stored data. Include clients, which update on their own schedule.

A distributed system never changes all at once. Old and new versions run side
by side during every deploy, and some data outlives every version that wrote
it. These questions check that a change can roll out, and roll back, one piece
at a time.

<a id="change-key-questions"></a>
## Key Questions

Pick a change you expect to make, like a new field, a renamed event, or a schema migration. Ask the question about the arrows and stores it touches, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#change-record-findings).

<a id="change-mixed-versions"></a>
### During a rollout, can old and new versions work with each other?

**Look at:** producers and consumers that deploy separately, and anything stored between them.

A rolling deploy means old and new instances serve traffic together. Jobs and events written by the old version get processed by the new one, and the reverse happens during a rollback. Browser tabs stay open for days and mobile apps for months, so the oldest client you still serve may be very old.

**Answers that should worry you**

- A new field, format, or required value breaks consumers that haven't been updated, and they aren't tolerant of what they don't expect.
- Jobs or messages queued by the old version fail on the new one.
- Cached pages or old clients call endpoints or load files the new version removed.
- Nobody knows which client versions are still in use.


<a id="change-rollback"></a>
### Can you roll back after the new version has written data?

**Look at:** changes to schemas, stored formats, and message formats.

Rolling back code is easy until the new code has written something the old code can't read. Then the rollback is a second outage. The usual fix is to split the change: first ship a version that can read the new form, then one that starts writing it.

**Answers that should worry you**

- The rollback plan is to redeploy the previous version, and it can't read the new data.
- A schema migration and the code that depends on it ship in one step.
- A destructive migration, like dropping a column, runs before every reader has stopped using it.


<a id="change-lockstep"></a>
### Which changes need more than one component or team to release together?

**Look at:** shared databases, shared schemas and libraries, events with many consumers, and vendor APIs.

Components that share a database, a schema, or a library can't change it alone. A topic anyone can subscribe to has consumers you may not know about. Vendors change and retire their APIs on their own schedule. Each of these turns a small change into a coordinated release.

**Answers that should worry you**

- Two services read and write the same tables.
- Nobody can list every consumer of an API or event.
- A change requires deploying several components in a particular order, or at the same moment.
- A vendor API you depend on has a retirement date nobody is tracking.


<a id="change-existing-data"></a>
### How will you change data that's already stored, at full size, while the system runs?

**Look at:** large tables, retained event logs, search indexes, and moves from one store to another.

Changing the shape of new data is a code change. Changing data that already exists is a migration: backfills, reindexes, replays, and moves between stores. At full size these can take hours or days, compete with production traffic, and leave a long stretch when some data is in the old form and some in the new.

**Answers that should worry you**

- The migration has only been tried on a small dataset.
- A backfill or reindex would compete with production for the same database.
- Retained events must stay readable by every future consumer, and nothing enforces that compatibility.
- A move between stores relies on writing to both, with no check that they match.


<a id="change-bad-change"></a>
### How far can a bad change spread before you stop it?

**Look at:** code deploys, configuration, feature flags, infrastructure, and permission changes.

Code deploys often go out gradually, with a canary and a way to stop. Configuration, feature flags, infrastructure, and permission changes often go everywhere at once, and they cause plenty of outages. Each kind of change needs a way to reach a small part of the system first, and a way to tell whether that part is healthy.

**Answers that should worry you**

- Configuration or flag changes apply everywhere instantly.
- There's no way to send a change to one zone, region, tenant, or slice of traffic first.
- Nobody could tell the canary was unhealthy until users complained.

<a id="change-record-findings"></a>
## Record findings

```
1. During a rollout, workers still on the old version reject order events that carry the new required field.
   - At risk: every accepted order reaches a completed, cancelled, or failed state
```

---

<a id="affordability"></a>

# Affordability

Whether your team can pay for this design in money, time, skills, and attention.

## Where to look

Every box you'll run or pay for, especially the new ones, and the arrows that carry the most requests or the most data.

Affordability is broader than the cloud bill. A design costs money to run,
time to build, skills to operate, and attention that would otherwise go to the
product. Every box and arrow adds to each of those. The same design can be
sensible for one organization and reckless for another with the same traffic,
so hold these answers against the [constraints](#start-constraints) you noted as well as
your musts.

<a id="affordability-key-questions"></a>
## Key Questions

Point at a box, especially a new one, ask the question, and hold the answer against your musts and constraints. If the design asks for more than you have, or you don't know, [note it](#affordability-record-findings).

<a id="affordability-who-runs-it"></a>
### Who will run each component, and have they run one before?

**Look at:** new kinds of components, especially brokers, clusters, and anything self-hosted.

Each component brings upgrades, patches, capacity planning, alerts, and someone to page at night. Managed services reduce that work without removing it, and their limits and failure modes become yours to learn. Count the components against the people who will own them.

**Answers that should worry you**

- Nobody on the team has run this kind of component in production.
- The owner is "the team" or "platform," with no named person or rotation.
- The number of services or deployables grows faster than the team.
- The design assumes a platform team, tooling, or on-call practice that doesn't exist yet.


<a id="affordability-cost-curve"></a>
### What does this cost at idle, at expected load, and at ten times that?

**Look at:** per-request and per-gigabyte charges on busy arrows, minimum cluster sizes, and vendor pricing tiers.

A rough estimate at three points is enough. At idle, find the floor: clusters, high-availability pairs, and always-on capacity, multiplied by every environment. At expected load, find which charges dominate. At ten times, look for jumps: a pricing tier, a bigger instance class, a vendor plan, a license.

**Answers that should worry you**

- The idle cost is most of the bill, and every environment pays it again.
- A per-request, per-message, or per-step charge sits on a hot path.
- Data transfer, logs, or metrics grow faster than traffic.
- A vendor's price jumps at a tier you'll reach soon.


<a id="affordability-fewer-boxes"></a>
### What would you not have to build, learn, or run with fewer boxes?

**Look at:** components that exist to support other components, and the tooling the design assumes.

Distribution brings its own work: message handling and retries, tracing, contract tests, a deploy pipeline per service, and a way for developers to run it all. That work takes time from the product, and it's often missing from the plan. Compare it with the simplest design that still meets your musts.

**Answers that should worry you**

- Nobody has compared the design with a simpler one that meets the same musts.
- A boundary exists for scale or team independence you won't need for years.
- A pattern comes from companies with different traffic, teams, or constraints than yours, or solves problems you don't have.
- Developers can't run or test a change without a shared environment.
- Building and maintaining the plumbing isn't in the plan, so it becomes toil.


<a id="affordability-exit-cost"></a>
### If this choice turns out wrong, what does it cost to back out?

**Look at:** vendors, proprietary services, and boundaries that would be hard to merge or move.

Some decisions are cheap to reverse and some aren't. Data you can't export, logic built on one provider's proprietary services, and service boundaries every team now depends on all raise the price of changing your mind. That's acceptable when it buys something. Make sure it does.

**Answers that should worry you**

- A vendor holds data you can't export in a usable form, like user credentials.
- Business logic is spread across one provider's proprietary services.
- Nobody knows what leaving would involve.

<a id="affordability-record-findings"></a>
## Record findings

```
1. The design adds a self-hosted Kafka cluster, and nobody on the team has run one in production.
   - At risk: C1 (team of four, no dedicated ops)
```

---

<a id="operability"></a>

# Operability

Whether people can see, understand, and safely fix the system in production.

## Where to look

Each must, followed end to end across every component it touches, and the controls an on-call engineer would reach for at 2 a.m.

A distributed system can be failing while every component reports healthy, and
the evidence is spread across many machines and vendors. These questions check
whether someone could notice, find the cause, and do something safe about it.

<a id="operability-key-questions"></a>
## Key Questions

Pick a must, imagine it failing at 2 a.m., and ask the question as the person who gets paged. If they couldn't answer, or you don't know, [note it](#operability-record-findings).

<a id="operability-noticing"></a>
### How would you know a must is failing while every component looks healthy?

**Look at:** musts about what must eventually happen, and work that happens out of the user's sight.

Per-component health says a box is up. It doesn't say orders are reaching a final state, notifications are going out, or the search index is current. Background work fails quietly. Measure the outcome itself: how many items complete, how long the oldest one has been waiting, how far behind each copy is.

**Answers that should worry you**

- Monitoring covers CPU, memory, and error rates per component, and nothing per must.
- Nobody watches dead-letter queues, retry counts, or the age of the oldest message.
- Vendor failures are discovered through support tickets.
- Alerts go to a team that can't fix the cause.


<a id="operability-follow-one"></a>
### Can you follow one user action across every component it touches?

**Look at:** paths that cross queues, workers, and vendors.

When one action goes wrong, someone has to find its trail: the request, the messages it produced, the jobs that ran, the vendor calls they made. That takes an identifier that travels with the work, logs that record it, and one place to search them.

**Answers that should worry you**

- The request ID stops at the first queue or background job.
- Each component logs to a different place, with no shared identifier.
- Vendor calls aren't logged with the vendor's own request ID, so nobody can ask the vendor about a specific one.
- Sampling keeps the boring traces and drops the failures.


<a id="operability-levers"></a>
### What can an operator safely do while something is going wrong?

**Look at:** the moves you'd make in an incident: pause, shed, drain, roll back, replay, fail over.

Good incident response uses a few prepared levers: pause a consumer, switch off a feature, move traffic away from a zone, roll back, replay failed work. Each one should be quick, tested, and safe to use under stress. Replaying is only safe if receivers handle [duplicates](#communication-duplicates).

**Answers that should worry you**

- The only lever is a code deploy.
- Nobody can see what changed recently across components, so nobody knows what to roll back.
- Switching off a feature means editing code or configuration by hand in production.
- Replaying failed messages would repeat their side effects.
- The levers exist, but nobody has used them outside an incident.


<a id="operability-stuck-work"></a>
### When one item gets stuck, how does someone find it and finish or undo it?

**Look at:** multi-step workflows, failed jobs, and items that can sit in an in-between state.

Some work will end up half done: an order paid but not confirmed, a job that failed every retry, a record waiting on a vendor that never called back. Someone has to find these, see where each one stopped, and push it forward or back. Without a tool for that, the tool becomes hand-written queries against the production database.

**Answers that should worry you**

- Nothing lists items that have been in an in-between state too long.
- Fixing one takes an engineer with production database access.
- Nobody can tell how far a stuck item got.

<a id="operability-record-findings"></a>
## Record findings

```
1. Failed fulfillment jobs land in a dead-letter queue nobody watches.
   - At risk: every accepted order reaches a completed, cancelled, or failed state
```

---

<a id="security"></a>

# Security

Where trust changes hands across your system, and how far a compromise can reach.

## Where to look

Every arrow that crosses a trust boundary, including the internal ones, and every credential your components use to call each other, vendors, or the cloud.

This lens looks at what distribution does to security: more boundaries, more
identities, more credentials, and more copies of data. It won't replace a
threat model, but it will show you
where you need one.

<a id="security-key-questions"></a>
## Key Questions

Point at an arrow or a component, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#security-record-findings).

<a id="security-trust-boundaries"></a>
### Where does each component stop trusting its caller, and what does it check there?

**Look at:** every arrow into a component, including internal calls, queue consumers, and webhooks.

A common design checks identity at the edge and trusts everything behind it. Then anything that can reach an internal endpoint, publish to a topic, or call a webhook URL acts with full trust. Mark where checks actually happen, and what gets past them.

**Answers that should worry you**

- Internal services accept any request that arrives from inside the network.
- Consumers act on any message on the topic, and anything with access can publish one.
- Inbound webhooks and callbacks aren't verified.
- A component can be made to fetch a URL its caller chooses, from inside your network.


<a id="security-on-behalf-of"></a>
### When a component acts for a user, whose permissions does it use?

**Look at:** calls and messages made on a user's behalf, especially by workers, jobs, and shared services.

A downstream service often sees only that a trusted service called it, not who the call is for. If it acts with its own broad permissions on IDs passed in the request or message, anyone who can steer those IDs can reach other users' or tenants' data. This is the confused deputy problem, and distributed designs create a lot of deputies.

**Answers that should worry you**

- Downstream services check which service is calling, not which user or tenant the call is for.
- The user or tenant ID comes from the message body instead of a verified identity.
- Caches, indexes, or queues shared across tenants are separated only by filters in application code.
- The user's full token is forwarded to every service, including vendors.


<a id="security-compromise-reach"></a>
### If one component or credential is compromised, what else can it reach?

**Look at:** service credentials, cloud roles, API keys, deploy pipelines, and network paths between components.

Assume an attacker gets one component's credentials. What they can do next depends on what those credentials allow and what that component can reach on the network. Shared logins, broad cloud roles, and long-lived keys turn one weak component into a way into everything.

**Answers that should worry you**

- Several components share one database login, cloud role, or API key.
- A component holds permissions it never uses in normal operation, like an admin key where a read-only one would do.
- Keys don't expire or rotate, and nobody knows everywhere they're used.
- The deploy pipeline can change every environment, and many people or tools can trigger it.


<a id="security-data-spread"></a>
### Where does sensitive data end up, including copies you didn't design?

**Look at:** your state map, plus logs, traces, analytics, queues, backups, and every vendor arrow.

Sensitive data spreads through the parts of a system nobody draws: request logs, error reports, traces, message payloads, analytics events, search indexes, support tools, and vendors. Each copy needs the same protection, and the same deletion, as the original.

**Answers that should worry you**

- Requests or message payloads are logged in full.
- A vendor receives whole records when it needs a few fields.
- Traffic between internal components isn't encrypted, because it's internal.
- Nobody can list everywhere one user's data is stored.

<a id="security-record-findings"></a>
## Record findings

```
1. The API gateway logs full request bodies, so card numbers end up in a log tool every dev can search.
   - At risk: customer payment details are never exposed
```

---

<a id="findings"></a>

# Record findings

## What counts as a finding

A finding is anything that puts one of your musts or constraints at risk,
or might. If something threatens your _why_ and no must covers it, record
it anyway and propose the _must_ you're missing.

Be selective. A review turns up plenty of tradeoffs that matter without
putting a must at risk. Keep those in Notes if they're worth keeping.

Write down the problem, not the fix. Several findings often share a cause,
so work out what to do about them later, with the whole list in view.

## Write each finding

Each finding is a numbered headline with labeled bullets beneath it:

```md
1. A confirmation email can go out for an order that never commits.
   - At risk: customers are only notified about real orders
   - How: The order handler sends the email, then commits. If the commit fails, the email has already gone.
```

The **headline** says what can go wrong in this system. Write it so a
teammate who wasn't in the room, and has never heard of SCALE OF ChAOS,
understands it. One problem per finding.

**At risk** names the must or constraint it threatens.

Add other bullets only when they help:

- **How:** the components and paths involved, when the headline doesn't
  make the mechanism clear.
- **Tradeoff:** any upside that may come along with this finding. A fact
  about the design, not a recommendation. The upside is often tied to another
  must: a cache that can serve stale data may be what keeps pages fast.
- **Original Question:** the question that led to this finding.
- **Idea:** a fix that came up. Park it here and move on. It isn't agreed,
  and it isn't a response.

Add your own, like `Assumption:` or `Note:`, if they help. For example,
`Note: hard to change after launch` tells whoever responds that this gets
harder to change once it ships. The numbers are labels for discussion. They
can change as you merge and split findings.

## Respond to each finding

Record first, respond second. Deciding how to respond to findings too
soon distracts from discovery and risks overlooking important context
that may influence your decisions. Once you have the list, add a
`Response:` line to each finding. You can do it in the review, in a later
pass, or in a process your team already has, like backlog triage.

- `Investigate`: you can't judge it without finding something out from
  docs, code, or someone who knows. Add a `Next:` saying what you need to
  learn. This often turns into a spike ticket.
- `Test assumption`: you think there is (or isn't) a problem, but you
  need to see how the system actually behaves. Add a `Next:` saying what
  you'll test. Remember that most issues arise from interactions, not
  simple failures, so be brutal. Combine failure modes. A test can run
  once to answer the question now. Or it can keep running in your build
  pipeline, a scheduled drill, or production monitoring (see
  [fitness functions](https://www.thoughtworks.com/insights/articles/fitness-function-driven-development),
  [consumer-driven contracts](https://martinfowler.com/articles/consumerDrivenContracts.html),
  [chaos engineering](https://principlesofchaos.org/),
  [game days](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_testing_resiliency_game_days_resiliency.html)), so you
  find out if the answer changes as the system does.
- `Revise design`: the design has to change. You don't need to know how
  yet. When you do address it, eliminate the possibility of any outcome
  you truly can't tolerate. Don't just make it less likely.
- `Accept tradeoff`: keep the design and live with the consequence. Add
  a `Why:` saying why it's acceptable. Do not accept risks only because
  the consequences seem unlikely. Accept risks because you can tolerate
  the negative outcome when it happens. Add a `Next:` saying how you'd
  find out if it goes bad. If you wouldn't know, say so. That may mean there's an Operability
  finding to add.
- `Defer to [who/when]`: the response belongs to someone else, or to you
  later: `Defer to product`, `Defer to Q2 planning`. Add a `Next:` saying
  what needs deciding.

A finding without a response is not an accepted risk. Nobody has agreed to
live with it yet.

A response says what happens next with a finding. It isn't the
architecture decision; that comes later. Rename the responses or add your
own if your team prefers, as long as someone outside the review can tell
what each one means.

## Example findings

```md
1. We don't know how long the broker keeps a message that fails every time it's processed.
   - At risk: every accepted order reaches a final state

2. The refund worker and the support tool can both change an order's payment status, and nothing says which one wins.
   - At risk: a customer is never charged twice for one order
   - How: Both write the status column directly. A support agent can mark an order unpaid while a refund is in flight, and the order gets charged again on retry.
   - Response: Revise design

3. During the nightly search reindex, about 1 in 500 order requests takes longer than 1,000 ms.
   - At risk: 99% of order requests complete within 1,000 ms
   - How: The reindex reads from the primary database and competes with order writes.
   - Tradeoff: The reindex keeps search results current. Running it less often would mean staler search.
   - Response: Accept tradeoff
   - Why: Well inside the 99% target, and the reindex runs at our lowest traffic.
   - Next: Alert if more than 1 in 200 order requests take longer than 1,000 ms during the reindex.
```

## Where findings go

Keep the review where your team keeps design material: a design doc, a
wiki page, or a markdown file in the repo.

From there, different findings go different places:

- Investigations, tests, and deferred decisions usually become spike
  tickets or similar.
- Tests that keep running go into your pipeline, drill schedule, or
  monitoring, with a link back to the finding so the reason for the check
  isn't lost (see
  [fitness functions](https://www.thoughtworks.com/insights/articles/fitness-function-driven-development),
  [consumer-driven contracts](https://martinfowler.com/articles/consumerDrivenContracts.html),
  [chaos engineering](https://principlesofchaos.org/),
  [game days](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_testing_resiliency_game_days_resiliency.html)).
- `Revise design` leads to further discussion and tickets for fixes,
  changes, ADRs, etc. Often multiple findings get addressed by one
  tradeoff or fix.
- Accepted tradeoffs stay with the design, so the next person knows they
  were deliberate.

---

<a id="guided"></a>

# Guided review

How to work a lens with the user in a full guided review, or when digging deeper after a quick assessment.

## Asking questions

Don't relay a Key Question. Bad:

> Question 3 of the Elasticity lens: "When demand exceeds capacity, what gets turned away first?" What gets turned away first when your demand exceeds capacity?

Good:

> I'm analyzing the Locality lens. I see an edge cache and serverless compute at the edge on your diagram, but I can't tell what's cached or what runs there. So that we can see whether any critical action makes long round trips: do any of your key user journeys need these edge functions to fetch data from distant stores before they can finish?

Or propose a finding and say what would change it:

> I've added a finding from the Agreement lens:
>
> **5. A user whose permissions are revoked can keep acting with them until their token expires.**
> - **At risk:** M4, users must never successfully perform actions they don't have permission to perform
> - **How:** Permissions live in a signed, long-lived JWT, and nothing invalidates it when an admin changes or revokes them. Services read permissions from the token to decide what the user can do.
>
> If there's already a way to expire permissions, like a revocation list or token versioning, let me know. Or if tokens are short-lived and that delay is acceptable, we can update M4 to say so.

## Example

This example shows one lens being worked with the user. The system is made up, and the review is already underway, so it starts partway through: preparation is done and two findings already exist.

Notice:

- The agent says what holds up in one sentence before raising anything. Optional, but helpful when noteworthy.
- It says where each inference comes from, such as the design doc.
- It stops asking once the answer can't change whether there's a finding, even if something is still unknown.

> **Agent:** Agreement lens. What works: Stock is reserved in the same Postgres transaction that creates the order, so two checkouts can't both take the last item.
>
> However, the doc says the app sends reads to the read replica by default, to take load off the primary. The case I'm worried about is a customer who changes their shipping address on the checkout page and places the order a moment later. If checkout reads the address from a replica that hasn't caught up, the order ships to the old address. Does checkout override the default and read the address from the primary?
>
> **User:** It reads from the replica. But lag is under a second.
>
> **Agent:** It seems plausible that changing an address and clicking "Place order" could happen within a second. If that's ever possible, orders would be sent to an old address. Replication lag also tends to be worst when the primary is busiest, which means more chance for this to happen during peak traffic. Do you know how far behind the replica gets at peak?
>
> **User:** No. We've seen it fall several seconds behind during the nightly backup, but we don't monitor it.
>
> **Agent:** This sounds like a finding that threatens the system's "Why": to process and ship products reliably. I'm proposing a new "Must": "Orders must never be shipped to the wrong address." Nothing else in Agreement puts the musts at risk.
>
> **3. An order can ship to a customer's old address if they change it and place the order before the read replica catches up.**
> - **At risk:** M7, orders must never be shipped to the wrong address
> - **How:** The new address is saved to the primary, but checkout reads it from the read replica. The replica has fallen several seconds behind during the nightly backup, and nobody has measured its lag at peak traffic.
> - **Tradeoff:** Reading from the replica takes load off the primary.
> - **Original Question:** Which decisions are made from a copy that might be behind?

---

SCALE OF ChAOS by Richard Peterson. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/
