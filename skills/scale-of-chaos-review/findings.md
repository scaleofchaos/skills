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

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/findings/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

