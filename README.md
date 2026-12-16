# From event order to booth sign-in

**Laqta · Shipped workflow · Zeiad Magdy Fouad, Founder & Product Lead**

An operator gets an event assignment on a phone, then sets up the event on a Windows photobooth. How do we make sure the right order is waiting on the second device?

![Workflow diagram. The team assigns an event order in the ERP. The operator gets a mobile notification. At sign-in, the booth shows the assigned order.](order-flow.svg)

## Why the last step matters

A notification tells the operator about an assignment. The operator still needs to access the order on the booth to prepare for the event. I worked with developers to connect order assignment, mobile notifications and booth sign-in. The operator can now access the assigned order on the device where setup happens.

## What I owned

- **Discovery.** I gathered feedback from operators and customers and translated their needs into software requirements.
- **Prioritization.** I set feature priorities across the Windows app and the web and mobile ERP software.
- **Delivery.** I worked with developers on implementation and functional testing, following the operator's task across devices.

I led the platform's transition from internal use to a subscription launch with early external customers. On the operations side, I trained team members to manage daily work as Laqta's event business grew to serve **1,500+ events across five cities**.

## How I would measure the workflow

The first question I would ask is whether operators can get ready without help. These are proposed measures for a future review.

| Measure | Definition | What it would reveal |
| --- | --- | --- |
| First sign-in success | Share of eligible first sign-ins where the correct assigned order appears without a retry | Whether the handoff works on the first attempt |
| Time to order | Median time from successful sign-in to the assigned order appearing, among successful attempts | How long the operator waits at the booth |
| Help requests | Missing-order support requests per 100 assigned events | How often an operator needs a second person to resolve the issue |

I would review failed attempts alongside time to order. A faster median can hide the operators who never saw their order.

## What happens when the order is missing?

I'm leading development of an assistant for guest support and booth troubleshooting. The following **design exercise** explores one possible support interaction using fictional data.

**[Read the proposed support flow](missing-order.md)** · [Review six test cases](test-cases.csv)

---

[Zeiad's GitHub profile](https://github.com/zeiadmagdy01) · [LinkedIn](https://www.linkedin.com/in/zeiad-magdy-4a10633a8/)
