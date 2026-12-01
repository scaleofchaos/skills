# Elasticity

How capacity keeps up as demand rises, falls, or spikes.

## Where to look

Everything that has to grow when demand grows, and everything those elastic things depend on: shared databases, partitions, connection pools, queues, and the limits that vendors and providers set.

Adding instances is easy. Elasticity is about what happens around
them: the shared things that don't grow, how fast new capacity shows up, and
what the system does when demand spikes before capacity grows.

<a id="key-questions"></a>
## Key Questions

Pick a path behind one of your musts. Start with any _must_ that's driving your need to scale out. Picture your expected peak, then several times that, and ask the question. Hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="cant-grow"></a>
### Which parts can't keep up when things around them grow?

**Look at:** what sits downstream of anything that scales out: databases, partitions, pools, and vendors.

Scaling out a tier multiplies its load on everything it calls. Somewhere there's a component that can't simply add copies: a primary database, a single partition, a lock, a connection limit, a vendor's rate limit, an account quota. Or perhaps it can't scale as fast as the callers can. Find it, and find out how much it can take. Most of these limits are written down in documentation or your provider's console, so you can check them now: multiply out what the design would open or send at peak, and compare.

**Answers that should worry you**

- **Connection caps:** More instances or workers would open more database connections than the database allows.
- **Scaling mismatch:** An upstream service scales fast, pushing a spike to a downstream service that scales slowly.
- **Rate limits and quotas:** A vendor's rate limit or a cloud account quota is below your peak, or nobody has checked.
- **Hot spots:** Work for one popular key, tenant, or partition all lands in one place, so adding capacity elsewhere doesn't help.
- **Cache dependence:** The database only survives peak load while the cache hit rate stays high. A flush, deploy, or cold start sends it everything all at once.


<a id="how-fast"></a>
### When demand spikes quickly, what happens before new capacity is ready?

**Look at:** autoscaling, known peaks, and anything that has to start or warm up before it helps.

Demand can jump in seconds: a launch, a push notification to every user, the top of the hour. New capacity takes time to be noticed, requested, started, and warmed up, and some of it may need human intervention. Compare how fast demand spikes with how fast capacity ramps up. If your system, or the one it replaces, runs today, traffic graphs show how fast actual spikes arrive. Your platform's documentation may say how fast it can add capacity.

**Answers that should worry you**

- **Scaling lag:** Scaling takes minutes but spikes take seconds.
- **Wrong signal:** Autoscaling watches a measure that doesn't track the real bottleneck, like CPU when the bottleneck is connections or queue age.
- **Scale-up side effects:** Adding capacity causes its own pause or load, like rebalancing partitions, warming caches, or opening connections.
- **Untested peak:** Nobody has run the system at the expected peak, even once.


<a id="too-much"></a>
### When demand exceeds capacity, what gets turned away first?

**Look at:** entry points, shared pools, and the queues in front of slow work.

Past its limit, something in every system waits, fails, or gets dropped, either by choice or by accident. Choosing means knowing which work matters most, rejecting the rest early and cheaply, and keeping one user or tenant from taking everyone's share.

**Answers that should worry you**

- **No shedding:** Nothing is turned away, so everything slows down until everything fails.
- **Mixed priorities:** Critical and nonessential work share the same pool, queue, or connection limit.
- **Noisy neighbor:** One user, tenant, or integration can consume capacity meant for everyone.
- **Unbounded queue:** A queue accepts everything, so overload shows up hours later as delay instead of now as an error.
- **Late rejection:** Work is turned away only after the expensive part, or keeps running after the caller has given up.


<a id="backlog"></a>
### When a backlog builds, how long does it take to clear, and what does clearing it do?

**Look at:** queues, streams, retry schedules, and batch jobs, especially after an outage.

A backlog shrinks only as fast as consumers outpace new arrivals. After an outage or a spike, surplus capacity may be small, so the backlog can take hours to clear. Scaling consumers to catch up pushes the extra load downstream. Meanwhile, the oldest work may no longer be worth doing.

**Answers that should worry you**

- **Low headroom:** Consumers at full speed are barely faster than peak arrivals.
- **Catch-up cascade:** Catching up would overload the database or vendor the consumers call.
- **Stale work first:** Old work is processed first while newer, more urgent work waits behind it.
- **Unknown drain time:** Nobody knows how long it would take to drain an hour, or a day, of work.

<a id="record-findings"></a>
## Record findings

```
1. At peak, the autoscaled web tier would open about twice the connections the database allows.
   - At risk: 99% of order requests complete within 1,000 ms
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/elasticity/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

