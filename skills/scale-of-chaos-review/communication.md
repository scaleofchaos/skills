# Communication

How parts of your system affect one another across a boundary.

## Where to look

Every arrow on your diagram. Start with the requests and messages that create or update items on your [state map](state.md). Treat queues and other brokers as separate components.

Assume any call or message can be slow, delivered more than once, or stop
partway through, and that the sender may not know which happened. The
questions below check what your design does in each case, whether you chose
that behavior or it came from a tool's default.

<a id="key-questions"></a>
## Key Questions

Point at an arrow on your diagram, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="no-response"></a>
### When a call or publish gets no response, how does the sender resolve whether it succeeded?

**Look at:** calls and publishes whose outcome one of your musts depends on.

A call may not have started, may still be running, or may have finished just before the response was lost. A publish may or may not have reached the broker. Some calls partly succeed, returning results for some items and errors for others. Many SDKs retry automatically, which turns this into [the next question](#duplicates).

**Answers that should worry you**

- The sender has no way to resolve it, so the user sees an error for something that may have worked.
- The sender retries, and nobody has checked [the next question](#duplicates).
- Errors in a partly successful response are ignored.


<a id="duplicates"></a>
### What happens if the receiver processes the same call or message twice?

**Look at:** receivers that change state or cause side effects, like charges, emails, or shipments.

Retries anywhere in the path, redelivery from queues and other services, and users clicking again all produce duplicates. Consider a duplicate that arrives a second later, one that arrives an hour later, and two that arrive at the same moment.

**Answers that should worry you**

- The receiver's work adds something, like sending a notification, creating a record, or incrementing a count, and nothing checks whether it already happened.
- You're counting on a broker's or SDK's "exactly once" guarantee to prevent duplicate work. It can keep a message from entering the queue twice, but if a worker does the work and fails before marking it done, the message comes back and the work happens again.
- Duplicate checks only remember recent calls, run after the side effect, or can let two copies through if they arrive at the same time.


<a id="out-of-step"></a>
### When a change and its message get out of step, what brings them back in line?

**Look at:** components that save a change and then send, publish, or schedule something.

A service or client might save a change but stop before sending what should follow it, like an event, a job, or a related record. It might send an email for a change that later rolls back. It might report a message as handled before the work is saved. Some gaps are fine: a lost "someone liked your post" notification may not matter. An order that never ships does.

**Answers that should worry you**

- Nothing fixes it, and nobody would notice.
- The handler saves and then sends, one after the other, and the plan for failure is a retry held in memory, which a crash loses.


<a id="whats-waiting"></a>
### If a call takes thirty seconds or a message waits an hour, what is waiting on it?

**Look at:** the calls and queues between the user and anything that can be slow.

For calls, follow the arrows back toward the user. At each component, ask how many of these waits it can hold at once, and what happens when it's full. For messages, ask what depends on the result arriving soon, and what happens if processing stops for longer than messages are kept or retried.

**Answers that should worry you**

- Nobody knows the timeouts, or some calls have none.
- A slow dependency fills up its callers until they can't serve anything else.
- Timeouts are longer than users will wait, so users refresh or leave while the work continues (this can be another source of duplicate user requests).
- The receiver keeps working on calls the caller has already abandoned.
- Nobody knows how long messages are kept or retried before they're dropped.


<a id="retry-amplification"></a>
### When a dependency starts failing, how many calls does one user action or event send it?

**Look at:** every layer that retries, from the client to the queue.

Count the retries at each layer: client, gateway or mesh, your code, libraries and SDKs, the platform, and queue redelivery. Then multiply them. That's an upper bound on calls to the failing service if there are no measures in place to limit it. For queues, also ask what happens to a message that fails every time it's processed.

**Answers that should worry you**

- Retries happen at more than one layer, have no limit, or all fire at the same moment.
- Retries multiply without understanding the cumulative effect on a failing downstream service. E.g., three attempts at each of five layers can send up to 243 calls to the failing service for one user action.
- Retries can keep an overloaded service from recovering even after the original problem is gone.
- A message that always fails is redelivered indefinitely or blocks the messages behind it.


<a id="blocking-calls"></a>
### Which calls does a critical action need answered before it can complete?

**Look at:** the synchronous calls behind each of your musts, including calls made by message consumers.

Trace the synchronous calls behind an action that one of your musts depends on. For each one, ask whether the action needs the answer now, or whether the work could happen later or be skipped. Message consumers count too: a consumer that has to call another service before it can finish has a synchronous dependency.

**Answers that should worry you**

- A nonessential feature, such as recommendations, analytics, or notifications, can block a critical action.
- Availability multiplies: five dependencies at 99.9% each leave the action at about 99.5%.
- Latency compounds the same way, especially when one call fans out to many.

<a id="record-findings"></a>
## Record findings

```
1. A confirmation email can go out for an order that never commits.
   - At risk: customers are only notified about real orders
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/communication/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

