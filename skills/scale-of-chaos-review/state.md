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

<a id="key-questions"></a>
## Key Questions

Point at an item on your state map, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="authority"></a>
### When copies of an item disagree, which one wins, and does every component agree?

**Look at:** items that live in more than one place or have more than one writer.

Your map names the authoritative copy. Check that the design agrees with it. A component that writes to a cache or index and treats that as done, or a service that keeps its own copy and changes it with its own logic, has quietly created a second authority. When a vendor holds the record, like a payment or an identity, your copy is the one that can be wrong.

**Answers that should worry you**

- Two components can each change the item, and nothing says which one wins.
- A cache, search index, or local copy is treated as the authority for decisions that matter.
- The vendor is authoritative, but your system acts on its own copy without checking.
- Nobody can say whether the event stream or the service's database is the record.


<a id="only-copy"></a>
### What state lives in only one place that can disappear?

**Look at:** instances, local disks, memory, single-node stores, and anything with a retention limit.

Deploys, scaling, and hardware failures replace instances. Caches evict and restart. Queues and streams delete messages after a retention period. Anything that exists only in one of those places is gone when it goes. Sometimes that's fine. Check that it's fine for the items your musts depend on.

**Answers that should worry you**

- Uploads, sessions, or job progress are kept on the instance that handled the request.
- A cache or in-memory store holds the only copy of something durable, like pending jobs.
- Work waits in a queue whose retention is shorter than your longest plausible outage.
- A vendor holds the only copy, and you can't export it.


<a id="rebuild"></a>
### If an item is lost or corrupted, what do you rebuild it from, and how long does it take?

**Look at:** authoritative stores, and derived copies that would be slow to rebuild.

Replicas protect you from a dead disk, not a bad write: a buggy deploy or a mistaken migration reaches every replica in seconds. Backups and event logs let you go back, but restoring one store to an earlier point leaves every other store, queue, and vendor where it was. Derived copies like search indexes can be rebuilt, but only from a source that still has everything, and only as fast as the rebuild runs.

**Answers that should worry you**

- Replication is the backup plan.
- Nobody has restored from backup, or a restore takes longer than your musts allow.
- After a restore, other stores and vendors would refer to records that no longer exist, and nothing would reconcile them.
- A derived copy can only be rebuilt by replaying events that have already aged out of retention.


<a id="deletes"></a>
### When an item is deleted or corrected, which copies keep the old version?

**Look at:** personal data, revoked permissions, and corrections that must take effect everywhere.

Normal updates usually have a path to every copy. Deletes and corrections often don't. They're rarer, they may travel as a different kind of event, and some copies, like logs, backups, retained streams, and vendor records, were never designed to change. Ask which copies must change, how quickly, and what keeps serving the old version until they do.

**Answers that should worry you**

- A deleted record or revoked permission still shows up in a cache, search index, or another service for hours.
- Personal data sits in a stream or log that keeps everything and can't remove one record, and there's no plan like crypto-shredding for it.
- Nobody knows which vendors received a copy.

<a id="record-findings"></a>
## Record findings

```
1. After a restore from backup, the payment provider would still hold charges for orders the database no longer has.
   - At risk: every accepted order reaches a completed, cancelled, or failed state
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/state/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

