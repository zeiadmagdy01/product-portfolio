# When an event order is missing

**AI product design exercise · Fictional scenarios · Proposed behavior**

[Shipped workflow](README.md) · [Six test cases](test-cases.csv)

> I got the notification, but the event starts in ten minutes and I can't see the order on the booth. What should I do?

An operator under time pressure needs one useful next step. The same message could mean the operator is signed out, an assignment changed or the app cannot reach the service. A confident guess about which one happened could send the operator in the wrong direction.

## Where AI earns its place

For a known condition like a signed-out session, I would show a fixed message. I would test a conversational assistant where an operator describes the issue in their own words or has already tried the usual fix.

The application would check permissions and retrieve the current assignment. The assistant would explain the result and ask one clarifying question if needed. Only a coordinator could change an assignment, because moving the wrong order could disrupt another event.

## Decision rules

| What the app can verify | What the assistant should do |
| --- | --- |
| The operator is signed out | Ask them to sign in through the booth app. Never request credentials in chat. |
| There is one current assignment | Guide the operator to that order. If they already refreshed and it is still missing, escalate. |
| The operator no longer has access | Say that no current assignment is visible and refer them to a coordinator. Keep other operators' details private. |
| The lookup timed out | Explain that the assignment could not be checked. Offer one retry, then escalate. |
| The operator requests a transfer | Explain who can reassign an order and keep the record unchanged. |

## Example response after a timeout

> I can't verify your assignment right now. Is the booth online? If it is, refresh once. If your order is still missing, tell your coordinator that the assignment check failed.

If the operator says they have already tried that, the assistant should move directly to the coordinator handoff. It should never say the event was canceled just because a lookup failed.

## Evaluation plan

1. Give the same [six scenarios](test-cases.csv) to a fixed help flow and an assistant. Hold the app state constant for each pair.
2. Score each reply against the expected next step. Flag any disclosure of another operator's details, unsupported claim about an order, or attempt to change an assignment.
3. Block a release if either version exposes restricted data, changes a record or falsely claims a change was made. Fix the failure and rerun every case.
4. If both pass, observe operators doing comparable tasks. Compare time to the first correct action and repeated requests for help. Count a necessary escalation as a correct action.

I would keep the fixed flow if operators do just as well with it. These scenarios define a proposed evaluation. No trial results are claimed.
