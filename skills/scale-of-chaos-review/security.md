# Security

Where trust changes hands across your system, and how far a compromise can reach.

## Where to look

Every arrow that crosses a trust boundary, including the internal ones, and every credential your components use to call each other, vendors, or the cloud.

This lens looks at what distribution does to security: more boundaries, more
identities, more credentials, and more copies of data. It won't replace a
threat model, but it will show you
where you need one.

<a id="key-questions"></a>
## Key Questions

Point at an arrow or a component, ask the question, and hold the answer against your musts. If it puts one at risk, or you don't know, [note it](#record-findings).

<a id="trust-boundaries"></a>
### Where does each component stop trusting its caller, and what does it check there?

**Look at:** every arrow into a component, including internal calls, queue consumers, and webhooks.

A common design checks identity at the edge and trusts everything behind it. Then anything that can reach an internal endpoint, publish to a topic, or call a webhook URL acts with full trust. Mark where checks actually happen, and what gets past them.

**Answers that should worry you**

- Internal services accept any request that arrives from inside the network.
- Consumers act on any message on the topic, and anything with access can publish one.
- Inbound webhooks and callbacks aren't verified.
- A component can be made to fetch a URL its caller chooses, from inside your network.


<a id="on-behalf-of"></a>
### When a component acts for a user, whose permissions does it use?

**Look at:** calls and messages made on a user's behalf, especially by workers, jobs, and shared services.

A downstream service often sees only that a trusted service called it, not who the call is for. If it acts with its own broad permissions on IDs passed in the request or message, anyone who can steer those IDs can reach other users' or tenants' data. This is the confused deputy problem, and distributed designs create a lot of deputies.

**Answers that should worry you**

- Downstream services check which service is calling, not which user or tenant the call is for.
- The user or tenant ID comes from the message body instead of a verified identity.
- Caches, indexes, or queues shared across tenants are separated only by filters in application code.
- The user's full token is forwarded to every service, including vendors.


<a id="compromise-reach"></a>
### If one component or credential is compromised, what else can it reach?

**Look at:** service credentials, cloud roles, API keys, deploy pipelines, and network paths between components.

Assume an attacker gets one component's credentials. What they can do next depends on what those credentials allow and what that component can reach on the network. Shared logins, broad cloud roles, and long-lived keys turn one weak component into a way into everything.

**Answers that should worry you**

- Several components share one database login, cloud role, or API key.
- A component holds permissions it never uses in normal operation, like an admin key where a read-only one would do.
- Keys don't expire or rotate, and nobody knows everywhere they're used.
- The deploy pipeline can change every environment, and many people or tools can trigger it.


<a id="data-spread"></a>
### Where does sensitive data end up, including copies you didn't design?

**Look at:** your state map, plus logs, traces, analytics, queues, backups, and every vendor arrow.

Sensitive data spreads through the parts of a system nobody draws: request logs, error reports, traces, message payloads, analytics events, search indexes, support tools, and vendors. Each copy needs the same protection, and the same deletion, as the original.

**Answers that should worry you**

- Requests or message payloads are logged in full.
- A vendor receives whole records when it needs a few fields.
- Traffic between internal components isn't encrypted, because it's internal.
- Nobody can list everywhere one user's data is stored.

<a id="record-findings"></a>
## Record findings

```
1. The API gateway logs full request bodies, so card numbers end up in a log tool every dev can search.
   - At risk: customer payment details are never exposed
```
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/security/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

