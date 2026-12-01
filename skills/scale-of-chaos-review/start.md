# Start a review

This framework asks a lot of _what might go wrong_. But it's critical
to start with _what must go right_, and _why_.

Write down the answers to the following questions. You'll
reference your answers throughout the review.

You can revise this iteratively during your review.

1. **Start with why.**

   Why does this system exist? Stick to one sentence if you can.

   Like _"...serve billions of video thumbnails around the world very fast"._

2. <a id="musts"></a> **Identify your musts.**

   Identify the few critical outcomes, journeys,
   and guarantees the system must get right. These are your _core requirements_.
   Much of the review will focus on things that put these core requirements at risk,
   and you'll reference them throughout the process.

   If you're proposing a change to an existing system, the purpose of your change
   should be one or more of your requirements, like _"...must support 10x user growth."_

   At least one must or constraint should explain why your design is distributed:
   a scale or latency target, a vendor you have to use, a team that owns its own
   service. You'll weigh findings against these reasons later.

   **What counts as a core requirement?**

   Only list your _musts_. Do not list every desired property of the system. This list
   can easily get very bloated with every stakeholder's pet requirement, so be
   opinionated and focused.

   _What truly must be true in your system, or the
   "why" will be at risk?_

   A well-framed _must_ is one that's critical, and you can clearly tell if it has been broken.

   Ask three questions to help discover your core requirements:

   **What must eventually happen?**\
   _These can be framed as user journeys with critical outcomes._
   - Good: "An accepted order must eventually reach a completed, cancelled, or failed state."
   - Bad: "Orders must be reliable." (vague)

   **What must never happen?**
   - Good: "A customer must never be charged twice for one purchase."
   - Bad: "The payment service must never fail." (impossible)

   **How well must it happen?**
   - Good: "99% of order requests must complete within 1,000 ms."
   - Bad: "Must be high performance." (no number)

   _These categories are a less rigorous, more practical application of [liveness and safety](https://en.wikipedia.org/wiki/Safety_and_liveness_properties)._

   If you can't say how you'd tell a must was broken, it's too vague.
   Break it down into several musts: _"highly available"_ might turn into which actions must
   succeed, how often, and how fast.

3. <a id="constraints"></a> **Note your constraints.**

   Take five minutes and jot down any relevant constraints. Team size. Skills. Budget. Deadline. Operational capacity.
   Regulatory constraints. Existing platforms you can't replace. This will help keep your architecture
   realistic.

4. <a id="diagram"></a> **Bring a design.**

   This framework is best when you have a proposed design in hand. A
   [Container Diagram](https://c4model.com/diagrams/container) will prove
   especially helpful, since spanning multiple containers is what
   makes your system distributed. Bring any design docs or ADRs behind
   the design or change, too.

   If the design changes or depends on systems that are already running,
   bring what you can see about them today: dashboards, alerts, and
   incident history. They help answer questions about real load and
   real failures.

   **What kind of design?**

   Any visual design (boxes and arrows) that shows the different
   containers in your system that work together over a network to comprise
   your system. We do not mean Docker containers. We mean things like:

   - Server-side web applications
   - Client-side web applications
   - Client-side desktop applications
   - Serverless functions
   - Mobile apps
   - Caches
   - Edge caches
   - Edge compute
   - API Gateways with retry logic or caching
   - Databases
   - Blob or content stores
   - Detached file systems
   - Queues, streams, and other buses

   Make sure queues, streams, and other brokers are their own
   boxes on your diagram, not implicit parts of arrows. Do the same for
   anything between components that stores data or retries
   on its own, like a caching proxy or an API gateway with retries.

5. <a id="boundary"></a> **Set your boundary.**

   Don't get distracted by parts of the system that don't serve your core
   requirements. You can often draw a literal line around the relevant parts
   of the system on a diagram.

   **What should be included?**

   Draw the smallest boundary that still contains the behavior and dependencies
   needed to evaluate your system or proposed change.
   Include anything whose state,
   communication, or failure could cause the requirements under review to be violated.

   **Definitely inside the review boundary:** Components whose behavior you
   control and that are critical to satisfying core requirements.
   _Consider clients (browsers, apps), caches, and other edge systems, not just your back end._

   **Likely inside the boundary:** Systems outside your control or outside the scope of the design,
   but whose state or behavior can still affect your guarantees. These can be auth providers,
   configuration management (like feature flagging), payment providers, and other
   third party systems whose availability and correctness are key to delivering your
   core requirements.

   **Out of scope:** Things that can't undermine your core requirements. Depending on your
   _why_ and core requirements, this often includes downstream dependencies like analytics.
   Be careful: some downstream dependencies like logging and observability tools may be crucial
   to operating your system. Ask "If this system were incorrect or unavailable, would
   it undermine the system's ability to deliver on core requirements?"

## Working through the lenses

Start with [State](state.md). You'll map your consequential state and answer
some [key questions](state.md#key-questions) about how your state works. Those
answers will be helpful for the rest of the review. After that, the SCALE OF ChAOS order of lenses is a good default.

You don't need to ask every question about every arrow or component. When
several use the same mechanism, like every consumer of a queue, answer once
and look for the exceptions. "We don't know" is a valid answer. If not knowing
could put a must at risk, [record it](findings.md) as a finding.

Many answers come from your tools: libraries, frameworks, queues, managed
services, and vendors. You don't need to know how they work inside, only what
they promise and what they leave to you. Their documentation usually says. A
tool that works well for other teams may still make tradeoffs that don't fit
your core requirements.
---

SCALE OF ChAOS by Richard Peterson. Source: https://scaleofchaos.com/start/. Licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Use and credit: https://scaleofchaos.com/license/

