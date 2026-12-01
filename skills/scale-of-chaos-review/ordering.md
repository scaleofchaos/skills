# Ordering

Where the sequence of events across components matters.

## Where to look

Consumers of queues, streams, and webhooks, and any item on your [state map](state.md) that more than one component or user can change. Look for logic that assumes it knows what happened first.

Separate components don't share a clock or a single line of events. Messages
take different paths, retries arrive late, and two machines can disagree about
what time it is. These questions find where your design depends on an order it
doesn't actually get.

<a id="key-questions"></a>
## Key Questions

Point at a consumer or a shared item, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="arrival-order"></a>
### What happens if related messages arrive in a different order than they were sent?

**Look at:** consumers of queues, streams, webhooks, and change events.

Many brokers keep order only within one queue or partition, and only until you process in parallel. Retries, redelivery, replays, and multiple producers all reorder. Related events on different topics, or from different vendors, have no order relative to each other at all. Consider an update that arrives before the create, a cancel that arrives before the order it cancels, and an event replayed days later.

**Answers that should worry you**

- The consumer assumes order, but messages are processed in parallel or retried later.
- Related events travel on different queues, topics, or webhooks.
- An old event can overwrite newer state, because the handler doesn't compare it with what it already knows.
- To keep order, everything goes through one partition or one consumer, which caps throughput.


<a id="racing-writes"></a>
### When two writes to the same item race, which one wins?

**Look at:** items that more than one component, user, or device can change.

Two components read an item, each changes it, and each writes it back. Unless something checks, the second write silently replaces the first. The same thing happens between two users, two browser tabs, or a device syncing changes it made offline.

**Answers that should worry you**

- Updates read, change, and write back without a version check, so concurrent changes are lost.
- The winner is whichever write arrives last, not whichever was made last.
- Offline or retried changes overwrite newer ones when they finally arrive.
- Nobody has decided what a user should see when their change loses.


<a id="clocks"></a>
### Which decisions compare timestamps from different machines?

**Look at:** "latest wins" rules, expirations, deadlines, and anything sorted by time across components.

Every machine's clock drifts, gets corrected, and occasionally jumps. A client's clock can say anything. Comparing a timestamp from one machine with a timestamp from another can put events in the wrong order, usually by milliseconds and on a bad day by much more.

**Answers that should worry you**

- Conflicts go to the newer timestamp, and timestamps come from different machines.
- A deadline or expiry is checked against a clock set by the client, or by a different server than the one that recorded the time.
- Events from different sources are sorted by their own timestamps to decide what happened first.


<a id="what-users-see"></a>
### Can a user see an effect before its cause, or see something go backward?

**Look at:** reads right after writes, notifications, and pages assembled from more than one copy.

A user who saves a change and reloads expects to see it. An answer shouldn't appear before the question it answers. A notification shouldn't link to something the user can't see yet. Each read may come from a different replica, cache, or service, and each may be at a different point.

**Answers that should worry you**

- Users don't see their own change right after making it, so they make it again.
- A notification or email arrives before the thing it points to is visible.
- Consecutive reads can hit different replicas, so data appears, disappears, and comes back.
- One page combines copies that are at different points, and the combination makes no sense.

<a id="record-findings"></a>
## Record findings

```
1. A delayed "payment failed" event can arrive after "payment succeeded" and cancel an order that was paid.
   - At risk: a paid order is never cancelled without a refund
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/ordering/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

