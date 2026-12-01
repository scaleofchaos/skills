# Agreement

Where parts of your system must make compatible decisions.

## Where to look

Your must-nevers and the rules behind them: things that must be unique, limits that can't be exceeded, work only one component may do, and facts two systems both keep, like your records and a vendor's.

Inside one database transaction, a rule like "never sell the same seat twice"
holds without much thought. Once the facts behind a rule live in more than one
place, or more than one component acts on them, something else has to keep
their decisions compatible. These questions find where that is, and what
happens when it doesn't.

<a id="key-questions"></a>
## Key Questions

Start with your must-nevers. Find the components and stores each one depends on, ask the question, and hold the answer against the must. If it puts the must at risk, or you don't know, [note it](#record-findings).

<a id="rules-across"></a>
### Which rules depend on facts held in more than one place, and what enforces them?

**Look at:** uniqueness, limits, balances, and anything there may only be one of.

A constraint or transaction can enforce a rule when everything it checks lives in one database. When the rule spans services, stores, partitions, or your system and a vendor, a check in one place and a write in another leaves a gap. Two requests can both check, both pass, and both write.

**Answers that should worry you**

- The rule is enforced by reading first and writing afterward, across a network.
- Uniqueness holds within one partition, region, or service, but the must is global.
- The rule is only enforced in the client.
- Nothing would detect the rule being broken, so there's no way to repair it.


<a id="only-one"></a>
### What must only one component do at a time, and what stops two from doing it?

**Look at:** scheduled jobs, leaders, locks, primaries, and anything described as a singleton.

A scaled-out service runs every copy of its code, including its scheduler. Failovers, deploys, network partitions, and long pauses can leave two components each believing it's the one in charge. A lock or lease with a timeout can expire while its holder is still working.

**Answers that should worry you**

- A scheduled job runs on every instance, so it runs once per instance.
- A lock can expire mid-task, and the store it protects still accepts writes from the old holder.
- A failover can leave two primaries or leaders accepting writes until someone notices.
- The only thing preventing two is that the deploy usually runs one copy.


<a id="partial-steps"></a>
### When an action spans several components or a vendor, what happens if a later step fails?

**Look at:** actions that touch more than one service, store, or vendor, like reserve, charge, and confirm.

Without a transaction across them, each step commits on its own. If the third step fails, the first two have already happened. Something has to finish the action or undo the earlier steps, and some steps can't be undone: an email is sent, money moves, a shipment leaves.

**Answers that should worry you**

- The plan assumes later steps won't fail.
- Undo steps exist on paper but have never run, or can fail themselves with nothing after them.
- An irreversible step, like a charge or a message to a customer, happens before the steps most likely to fail.
- Nothing records how far the action got, so nobody can tell what to finish or undo.


<a id="stale-decisions"></a>
### Which decisions are made from a copy that might be behind?

**Look at:** permission checks, availability and price checks, and consumers that read data right after being told it changed.

Caches, replicas, search indexes, and one service's copy of another service's data all lag their authority, usually by milliseconds and sometimes by much more. A consumer told about a change may read a replica that hasn't seen it yet. Slightly old data is often fine to display. Acting on it is riskier.

**Answers that should worry you**

- Access checks read a cached copy of permissions, so revoked access keeps working for a while.
- A worker gets a message about a new record, reads from a replica, and doesn't find it.
- Availability, limits, or prices are checked against a copy, and the decision can't be taken back.
- Nobody knows how far behind each copy can get under load.

<a id="record-findings"></a>
## Record findings

```
1. Two checkout requests can both see the last seat as free and both book it.
   - At risk: the same seat is never confirmed for two reservations
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/agreement/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

