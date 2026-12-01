# Change

Whether you can deploy, migrate, and evolve the system one piece at a time.

## Where to look

Every arrow whose two ends deploy separately, and whatever waits between them: queued jobs, retained events, cached pages, and stored data. Include clients, which update on their own schedule.

A distributed system never changes all at once. Old and new versions run side
by side during every deploy, and some data outlives every version that wrote
it. These questions check that a change can roll out, and roll back, one piece
at a time.

<a id="key-questions"></a>
## Key Questions

Pick a change you expect to make, like a new field, a renamed event, or a schema migration. Ask the question about the arrows and stores it touches, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="mixed-versions"></a>
### During a rollout, can old and new versions work with each other?

**Look at:** producers and consumers that deploy separately, and anything stored between them.

A rolling deploy means old and new instances serve traffic together. Jobs and events written by the old version get processed by the new one, and the reverse happens during a rollback. Browser tabs stay open for days and mobile apps for months, so the oldest client you still serve may be very old.

**Answers that should worry you**

- A new field, format, or required value breaks consumers that haven't been updated, and they aren't tolerant of what they don't expect.
- Jobs or messages queued by the old version fail on the new one.
- Cached pages or old clients call endpoints or load files the new version removed.
- Nobody knows which client versions are still in use.


<a id="rollback"></a>
### Can you roll back after the new version has written data?

**Look at:** changes to schemas, stored formats, and message formats.

Rolling back code is easy until the new code has written something the old code can't read. Then the rollback is a second outage. The usual fix is to split the change: first ship a version that can read the new form, then one that starts writing it.

**Answers that should worry you**

- The rollback plan is to redeploy the previous version, and it can't read the new data.
- A schema migration and the code that depends on it ship in one step.
- A destructive migration, like dropping a column, runs before every reader has stopped using it.


<a id="lockstep"></a>
### Which changes need more than one component or team to release together?

**Look at:** shared databases, shared schemas and libraries, events with many consumers, and vendor APIs.

Components that share a database, a schema, or a library can't change it alone. A topic anyone can subscribe to has consumers you may not know about. Vendors change and retire their APIs on their own schedule. Each of these turns a small change into a coordinated release.

**Answers that should worry you**

- Two services read and write the same tables.
- Nobody can list every consumer of an API or event.
- A change requires deploying several components in a particular order, or at the same moment.
- A vendor API you depend on has a retirement date nobody is tracking.


<a id="existing-data"></a>
### How will you change data that's already stored, at full size, while the system runs?

**Look at:** large tables, retained event logs, search indexes, and moves from one store to another.

Changing the shape of new data is a code change. Changing data that already exists is a migration: backfills, reindexes, replays, and moves between stores. At full size these can take hours or days, compete with production traffic, and leave a long stretch when some data is in the old form and some in the new.

**Answers that should worry you**

- The migration has only been tried on a small dataset.
- A backfill or reindex would compete with production for the same database.
- Retained events must stay readable by every future consumer, and nothing enforces that compatibility.
- A move between stores relies on writing to both, with no check that they match.


<a id="bad-change"></a>
### How far can a bad change spread before you stop it?

**Look at:** code deploys, configuration, feature flags, infrastructure, and permission changes.

Code deploys often go out gradually, with a canary and a way to stop. Configuration, feature flags, infrastructure, and permission changes often go everywhere at once, and they cause plenty of outages. Each kind of change needs a way to reach a small part of the system first, and a way to tell whether that part is healthy.

**Answers that should worry you**

- Configuration or flag changes apply everywhere instantly.
- There's no way to send a change to one zone, region, tenant, or slice of traffic first.
- Nobody could tell the canary was unhealthy until users complained.

<a id="record-findings"></a>
## Record findings

```
1. During a rollout, workers still on the old version reject order events that carry the new required field.
   - At risk: every accepted order reaches a completed, cancelled, or failed state
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/change/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

