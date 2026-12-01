# Guided review

How to work a lens with the user in a full guided review, or when digging deeper after a quick assessment.

## Asking questions

Don't relay a Key Question. Bad:

> Question 3 of the Elasticity lens: "When demand exceeds capacity, what gets turned away first?" What gets turned away first when your demand exceeds capacity?

Good:

> I'm analyzing the Locality lens. I see an edge cache and serverless compute at the edge on your diagram, but I can't tell what's cached or what runs there. So that we can see whether any critical action makes long round trips: do any of your key user journeys need these edge functions to fetch data from distant stores before they can finish?

Or propose a finding and say what would change it:

> I've added a finding from the Agreement lens:
>
> **5. A user whose permissions are revoked can keep acting with them until their token expires.**
> - **At risk:** M4, users must never successfully perform actions they don't have permission to perform
> - **How:** Permissions live in a signed, long-lived JWT, and nothing invalidates it when an admin changes or revokes them. Services read permissions from the token to decide what the user can do.
>
> If there's already a way to expire permissions, like a revocation list or token versioning, let me know. Or if tokens are short-lived and that delay is acceptable, we can update M4 to say so.

## Example

This example shows one lens being worked with the user. The system is made up, and the review is already underway, so it starts partway through: preparation is done and two findings already exist.

Notice:

- The agent says what holds up in one sentence before raising anything. Optional, but helpful when noteworthy.
- It says where each inference comes from, such as the design doc.
- It stops asking once the answer can't change whether there's a finding, even if something is still unknown.

> **Agent:** Agreement lens. What works: Stock is reserved in the same Postgres transaction that creates the order, so two checkouts can't both take the last item.
>
> However, the doc says the app sends reads to the read replica by default, to take load off the primary. The case I'm worried about is a customer who changes their shipping address on the checkout page and places the order a moment later. If checkout reads the address from a replica that hasn't caught up, the order ships to the old address. Does checkout override the default and read the address from the primary?
>
> **User:** It reads from the replica. But lag is under a second.
>
> **Agent:** It seems plausible that changing an address and clicking "Place order" could happen within a second. If that's ever possible, orders would be sent to an old address. Replication lag also tends to be worst when the primary is busiest, which means more chance for this to happen during peak traffic. Do you know how far behind the replica gets at peak?
>
> **User:** No. We've seen it fall several seconds behind during the nightly backup, but we don't monitor it.
>
> **Agent:** This sounds like a finding that threatens the system's "Why": to process and ship products reliably. I'm proposing a new "Must": "Orders must never be shipped to the wrong address." Nothing else in Agreement puts the musts at risk.
>
> **3. An order can ship to a customer's old address if they change it and place the order before the read replica catches up.**
> - **At risk:** M7, orders must never be shipped to the wrong address
> - **How:** The new address is saved to the primary, but checkout reads it from the read replica. The replica has fallen several seconds behind during the nightly backup, and nobody has measured its lag at peak traffic.
> - **Tradeoff:** Reading from the replica takes load off the primary.
> - **Original Question:** Which decisions are made from a copy that might be behind?

---

SCALE OF ChAOS by Richard Peterson. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/
