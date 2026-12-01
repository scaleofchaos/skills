---
name: scale-of-chaos-review
description: "Runs a SCALE OF ChAOS architecture review with the user: eleven lenses for finding what a distributed design puts at risk. Use when the user asks for a SCALE OF ChAOS review or mentions SCALE OF ChAOS. Also relevant when the user is designing or changing a system whose parts communicate over a network, such as adding a cache, queue, service or vendor integration, and has not asked for a review."
license: CC-BY-4.0
metadata:
  version: "2026-12-01"
  author: Richard Peterson
  website: "https://scaleofchaos.com"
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

- [Start a review](start.md): what goes in the prep package, with examples. Read it in Step 1.
- [Record findings](findings.md): what counts as a finding, its fields, and what each response means. Read it before your first finding.
- [Guided review](guided.md): how to work a lens with the user, with an example. Read it before the first lens of a full guided review, or before digging deeper after a quick assessment.
- One page per lens. Read each when you reach it. Its Key Questions are prompts for your reasoning, not a strict script.
  - [State](state.md): What the system has to remember for its musts to hold, and whether every part of it relies on the right copy.
  - [Communication](communication.md): What happens on each call or message when the sender can't be sure what happened on the other side of a network boundary.
  - [Agreement](agreement.md): Whether components that act separately still make compatible decisions when a rule depends on more than one place or actor.
  - [Locality](locality.md): How the distances between data, work, and users shape what the system can do, how it might fail, and what it takes to run.
  - [Elasticity](elasticity.md): Whether capacity can keep up as demand rises, falls, and spikes.
  - [Ordering](ordering.md): Where the system depends on knowing what happened first, across components that share no clock or single timeline.
  - [Failure](failure.md): What the rest of the system does when a whole component or dependency is down, slow, or wrong.
  - [Change](change.md): Whether the system can evolve effectively when its parts can't change all at once.
  - [Affordability](affordability.md): Whether the team can pay for the design in money, time, skills, and attention.
  - [Operability](operability.md): Whether the people responsible can understand what the system is doing in production and safely set it right.
  - [Security](security.md): How trust is granted and limited as work and data move between components.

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

Read [Start a review](start.md). It defines each part of the prep package. Use the first sections of the review template (Step 6) as the format. Then draft the package yourself from whatever the user gave you (docs, ADRs, diagrams, screenshots, notes):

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

Before you ask, try to answer from the design. Ask about the specific thing your analysis couldn't determine, and say how the answer affects the review. When you can't tell whether something is a finding, say what you think and what information would decide it. [Guided review](guided.md) shows how.

## Findings

Record findings as you go, without responses, in the format on [Record findings](findings.md) and in the template (Step 6). Include only the fields that help, plus your own when useful.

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

Once Findings are finished, ask the user whether to keep them as they are or choose responses now. If now, add a `Response:` line to each finding, using the responses and follow-up fields on [Record findings](findings.md) or the user's own, and work through them with the user. Mark each response you write `(proposed)`.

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

SCALE OF ChAOS by Richard Peterson. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/
