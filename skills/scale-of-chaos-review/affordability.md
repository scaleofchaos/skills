# Affordability

Whether your team can pay for this design in money, time, skills, and attention.

## Where to look

Every box you'll run or pay for, especially the new ones, and the arrows that carry the most requests or the most data.

Affordability is broader than the cloud bill. A design costs money to run,
time to build, skills to operate, and attention that would otherwise go to the
product. Every box and arrow adds to each of those. The same design can be
sensible for one organization and reckless for another with the same traffic,
so hold these answers against the [constraints](start.md#constraints) you noted as well as
your musts.

<a id="key-questions"></a>
## Key Questions

Point at a box, especially a new one, ask the question, and hold the answer against your musts and constraints. If the design asks for more than you have, or you don't know, [note it](#record-findings).

<a id="who-runs-it"></a>
### Who will run each component, and have they run one before?

**Look at:** new kinds of components, especially brokers, clusters, and anything self-hosted.

Each component brings upgrades, patches, capacity planning, alerts, and someone to page at night. Managed services reduce that work without removing it, and their limits and failure modes become yours to learn. Count the components against the people who will own them.

**Answers that should worry you**

- Nobody on the team has run this kind of component in production.
- The owner is "the team" or "platform," with no named person or rotation.
- The number of services or deployables grows faster than the team.
- The design assumes a platform team, tooling, or on-call practice that doesn't exist yet.


<a id="cost-curve"></a>
### What does this cost at idle, at expected load, and at ten times that?

**Look at:** per-request and per-gigabyte charges on busy arrows, minimum cluster sizes, and vendor pricing tiers.

A rough estimate at three points is enough. At idle, find the floor: clusters, high-availability pairs, and always-on capacity, multiplied by every environment. At expected load, find which charges dominate. At ten times, look for jumps: a pricing tier, a bigger instance class, a vendor plan, a license.

**Answers that should worry you**

- The idle cost is most of the bill, and every environment pays it again.
- A per-request, per-message, or per-step charge sits on a hot path.
- Data transfer, logs, or metrics grow faster than traffic.
- A vendor's price jumps at a tier you'll reach soon.


<a id="fewer-boxes"></a>
### What would you not have to build, learn, or run with fewer boxes?

**Look at:** components that exist to support other components, and the tooling the design assumes.

Distribution brings its own work: message handling and retries, tracing, contract tests, a deploy pipeline per service, and a way for developers to run it all. That work takes time from the product, and it's often missing from the plan. Compare it with the simplest design that still meets your musts.

**Answers that should worry you**

- Nobody has compared the design with a simpler one that meets the same musts.
- A boundary exists for scale or team independence you won't need for years.
- A pattern comes from companies with different traffic, teams, or constraints than yours, or solves problems you don't have.
- Developers can't run or test a change without a shared environment.
- Building and maintaining the plumbing isn't in the plan, so it becomes toil.


<a id="exit-cost"></a>
### If this choice turns out wrong, what does it cost to back out?

**Look at:** vendors, proprietary services, and boundaries that would be hard to merge or move.

Some decisions are cheap to reverse and some aren't. Data you can't export, logic built on one provider's proprietary services, and service boundaries every team now depends on all raise the price of changing your mind. That's acceptable when it buys something. Make sure it does.

**Answers that should worry you**

- A vendor holds data you can't export in a usable form, like user credentials.
- Business logic is spread across one provider's proprietary services.
- Nobody knows what leaving would involve.

<a id="record-findings"></a>
## Record findings

```
1. The design adds a self-hosted Kafka cluster, and nobody on the team has run one in production.
   - At risk: C1 (team of four, no dedicated ops)
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/affordability/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

