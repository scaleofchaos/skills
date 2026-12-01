# Operability

Whether people can see, understand, and safely fix the system in production.

## Where to look

Each must, followed end to end across every component it touches, and the controls an on-call engineer would reach for at 2 a.m.

A distributed system can be failing while every component reports healthy, and
the evidence is spread across many machines and vendors. These questions check
whether someone could notice, find the cause, and do something safe about it.

<a id="key-questions"></a>
## Key Questions

Pick a must, imagine it failing at 2 a.m., and ask the question as the person who gets paged. If they couldn't answer, or you don't know, [note it](#record-findings).

<a id="noticing"></a>
### How would you know a must is failing while every component looks healthy?

**Look at:** musts about what must eventually happen, and work that happens out of the user's sight.

Per-component health says a box is up. It doesn't say orders are reaching a final state, notifications are going out, or the search index is current. Background work fails quietly. Measure the outcome itself: how many items complete, how long the oldest one has been waiting, how far behind each copy is.

**Answers that should worry you**

- Monitoring covers CPU, memory, and error rates per component, and nothing per must.
- Nobody watches dead-letter queues, retry counts, or the age of the oldest message.
- Vendor failures are discovered through support tickets.
- Alerts go to a team that can't fix the cause.


<a id="follow-one"></a>
### Can you follow one user action across every component it touches?

**Look at:** paths that cross queues, workers, and vendors.

When one action goes wrong, someone has to find its trail: the request, the messages it produced, the jobs that ran, the vendor calls they made. That takes an identifier that travels with the work, logs that record it, and one place to search them.

**Answers that should worry you**

- The request ID stops at the first queue or background job.
- Each component logs to a different place, with no shared identifier.
- Vendor calls aren't logged with the vendor's own request ID, so nobody can ask the vendor about a specific one.
- Sampling keeps the boring traces and drops the failures.


<a id="levers"></a>
### What can an operator safely do while something is going wrong?

**Look at:** the moves you'd make in an incident: pause, shed, drain, roll back, replay, fail over.

Good incident response uses a few prepared levers: pause a consumer, switch off a feature, move traffic away from a zone, roll back, replay failed work. Each one should be quick, tested, and safe to use under stress. Replaying is only safe if receivers handle [duplicates](communication.md#duplicates).

**Answers that should worry you**

- The only lever is a code deploy.
- Nobody can see what changed recently across components, so nobody knows what to roll back.
- Switching off a feature means editing code or configuration by hand in production.
- Replaying failed messages would repeat their side effects.
- The levers exist, but nobody has used them outside an incident.


<a id="stuck-work"></a>
### When one item gets stuck, how does someone find it and finish or undo it?

**Look at:** multi-step workflows, failed jobs, and items that can sit in an in-between state.

Some work will end up half done: an order paid but not confirmed, a job that failed every retry, a record waiting on a vendor that never called back. Someone has to find these, see where each one stopped, and push it forward or back. Without a tool for that, the tool becomes hand-written queries against the production database.

**Answers that should worry you**

- Nothing lists items that have been in an in-between state too long.
- Fixing one takes an engineer with production database access.
- Nobody can tell how far a stuck item got.

<a id="record-findings"></a>
## Record findings

```
1. Failed fulfillment jobs land in a dead-letter queue nobody watches.
   - At risk: every accepted order reaches a completed, cancelled, or failed state
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/operability/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

