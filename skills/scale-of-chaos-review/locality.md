# Locality

Where data and work live, relative to each other and to your users.

## Where to look

The distance behind each arrow: between users and your servers, between zones and regions, and out to vendors. Note where each copy on your [state map](state.md) sits relative to the work that reads it.

On a diagram, every arrow is the same length. In production, a call inside one
machine takes microseconds, a call to another region takes tens of
milliseconds, and moving data between zones, regions, and providers is usually
billed by the gigabyte. Placement decides which of those your design pays, and
how often.

<a id="key-questions"></a>
## Key Questions

Trace the path behind one of your musts, note where each step runs, and ask the question. Hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="round-trips"></a>
### How many network round trips does a critical action make, and how far does each one go?

**Look at:** the paths behind your "how well" musts, including the client's own requests.

Count round trips that happen one after another, not components. A loop that calls another service once per item, a page that loads in waves of requests, and a data layer that fetches related rows one at a time all multiply distance. Twenty round trips that take nothing on a laptop can take most of a second between regions.

**Answers that should worry you**

- Something calls across the network once per item in a list.
- A request path crosses regions, or hops between zones, on every call.
- Latency was measured with everything on one machine or in one zone.
- A client on a slow mobile connection makes many requests one after another before it can show anything.


<a id="affinity"></a>
### What work has to run where one particular copy of its data lives?

**Look at:** writes to a single primary, sticky sessions, long-lived connections, and files on local disk.

Some work can run anywhere. Other work has to reach one specific place: the primary database in one region, the server holding a user's open connection, the instance with a file on its disk. That affinity decides where requests get routed, what happens when that place is far away or replaced, and how evenly load spreads.

**Answers that should worry you**

- Something a later request needs is stored on the instance that handled an earlier one.
- Users far from the primary region wait on every write.
- A message for a connected user has to reach the one server holding that user's connection, and nothing routes it there.
- Replacing or scaling an instance breaks sessions, connections, or files pinned to it.


<a id="nearby-copies"></a>
### When a copy near the reader is stale, missing, or meant for someone else, what happens?

**Look at:** CDNs, edge and gateway caches, client caches, and replicas in other regions.

Copies near the reader make reads faster and take load off the origin. They also decide who sees what. A shared cache keyed only by URL hands one user's response to the next. A copy that can't be purged keeps serving a mistake. A copy on a client device can outlive every fix you ship.

**Answers that should worry you**

- Personalized or access-controlled responses can land in a shared cache whose key doesn't include who's asking.
- There's no fast way to purge a wrong copy, or a purge sends every request to the origin at once.
- Clients keep long-lived copies, like offline data, that nothing can update or invalidate.


<a id="data-movement"></a>
### What data crosses zones, regions, or providers, and how much of it?

**Look at:** replication, chatty service-to-service traffic, batch jobs, media, and traffic to vendors.

Data that stays inside a zone is usually cheap and fast to move. Data that crosses zones, regions, or out to the internet and other providers usually costs per gigabyte and adds latency. For large or frequent jobs, moving the computation to the data is often cheaper than the reverse.

**Answers that should worry you**

- Services that talk constantly run in different zones, so every request pays to cross.
- A job pulls a whole dataset across the network to compute something small.
- Large files flow through your servers instead of straight from storage or a CDN.
- Nobody has estimated transfer volume at expected load.


<a id="where-allowed"></a>
### Where is each kind of data allowed to live?

**Look at:** personal, regulated, or contract-bound data, and every copy of it.

Laws, contracts, and customer commitments can limit which countries or providers may store or process some data. The primary database is usually placed with that in mind. Copies often aren't: backups replicated to another region, logs shipped to a vendor, responses cached at edge locations worldwide, records synced to a support tool.

**Answers that should worry you**

- Nobody has asked whether any rules apply.
- The primary store is in the right place, but replicas, backups, logs, or vendors are not.
- Serving users in a new region would mean splitting data the design assumes lives in one place.

<a id="record-findings"></a>
## Record findings

```
1. The product page makes twelve calls in sequence to a pricing service in another region.
   - At risk: 99% of order requests complete within 1,000 ms
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/locality/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

