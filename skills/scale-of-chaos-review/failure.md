# Failure

What the rest of the system does when part of it is down or unhealthy.

## Where to look

Each component and vendor your musts depend on, and the things you assume are always there: DNS, identity, configuration, secrets, and your cloud provider's own services.

[Communication](communication.md) asked what happens when a single call goes
wrong. Failure assumes a whole component is down, slow, or quietly wrong, and
asks what the rest of the system does about it.

<a id="key-questions"></a>
## Key Questions

Point at a component, imagine it gone or misbehaving, and ask the question. Hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="degraded"></a>
### While a component is down, what do users get instead?

**Look at:** each component and vendor on the path of a must, including the ones you assume never fail.

Choose on purpose: fail the action, serve something stale, accept the work and finish it later, or switch a feature off. Each choice protects some musts and risks others. A fallback that only runs during outages is code that rarely runs, so it may not work when it's finally needed.

**Answers that should worry you**

- There's no designed answer, so users get whatever error comes out.
- Identity, DNS, configuration, or feature flags have no plan, because they're assumed to be always up.
- Work is accepted for later, but nothing guarantees later happens.
- The fallback has never run in production.


<a id="fail-together"></a>
### Which components fail together?

**Look at:** anything you count as redundant, and anything many components share.

Redundancy only helps if the copies fail independently. Two instances in one zone, two services on one database, two regions running the same bad configuration, or two vendors on the same cloud provider share a fate. So does everything behind a shared cache, cluster, credential, or deploy.

**Answers that should worry you**

- Replicas or instances meant to cover for each other run in the same zone, host, or cluster.
- One store, cache, or broker serves several unrelated jobs, so its failure takes all of them down.
- A single bad request, tenant, or input can reach every instance and crash each one in turn.


<a id="recovery"></a>
### What does recovery itself depend on?

**Look at:** failover, restarts, restores, and the tools and people that run them.

Recovery is a process with its own dependencies. Failing over may need DNS changes, new instances, or a cloud control plane that's having the same bad day. Restarting may need a configuration service, a secrets store, or the component that just failed. A replica promoted after asynchronous replication may be missing the last writes users were told had succeeded.

**Answers that should worry you**

- Recovery means launching or changing resources during the incident, which depends on the provider's control plane working.
- Components need each other to start, so they can't all come back at once.
- Failover can lose writes that users saw succeed.
- Scheduled jobs that should have run during the outage are skipped, or all run at once when it ends.
- Nobody has done a failover or a full restart, so nobody knows how long it takes.


<a id="health"></a>
### What decides a component is unhealthy, and what happens when it's wrong?

**Look at:** health checks, load balancers, failure detectors, and automatic failover.

Automation acts on what health checks report. A few down services can send more traffic to the healthy services, which can fail health checks because of the load they are processing. A shallow health check keeps sending traffic to an instance that's technically up but failing every request. A deep check that tests dependencies can mark every instance unhealthy at once when one shared dependency fails. Detection that's too eager fails over during a slow moment; detection that's too slow keeps a dead component in rotation. Detection that takes services out of rotation without regard for context may cause cascading failures.

**Answers that should worry you**

- Health checks pass while the instance fails real requests.
- Every instance's health check depends on the same database or service, so one temporary issue removes them all.
- Automatic failover can trigger on a short delay and flap back and forth, or leave two primaries.
- Traffic overload causes health check failures, removing instances when [more should be added](elasticity.md).

<a id="record-findings"></a>
## Record findings

```
1. Every web server's health check queries the database, so a 30-second database failover removes all of them from the load balancer.
   - At risk: 99% of order requests complete within 1,000 ms
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/failure/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

