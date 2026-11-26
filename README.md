# Vista Logic Dispatch

A public engineering case study for Vista’s interactive UAE delivery workflow. [Try the demo](https://www.vistabylara.com/services/logistics-software-development-dubai).

[![Vista Logic dispatch workflow](assets/dispatch-workflow.png)](assets/dispatch-workflow.png)

## The operational problem

An incomplete address can leave a delivery stuck between the driver, dispatcher and customer. The demo shows how an exception returns to a queue with an owner, a reason and a next action.

## Workflow

| Stage | Decision or action | Evidence to check in the demo |
| --- | --- | --- |
| Order intake | A sample Shopify order enters the dispatch workflow | The order is available for assignment |
| Assignment | Dispatcher reviews the window and assigns a driver | The assigned driver receives the order |
| Address exception | Driver flags the missing building number | Dispatcher sees the reason and time |
| Reschedule | Dispatcher corrects the address and sets a new window | Driver sees the updated instructions |
| Proof of delivery | Driver completes the delivery | The order displays its completion evidence |

## Reference design

Use a stable order ID across dispatch and delivery. Record each status change with its actor and timestamp. Treat the address exception as an actionable event, with the dispatcher responsible for resolving it. Tie completion evidence back to the same order record.

## Evaluation

Run the five steps in order. Confirm that the exception stays visible until the dispatcher resolves it, that the driver receives the corrected details, and that proof of delivery appears against the original order. This is a public demonstration with a sample order. Production integration and performance figures require project-specific validation.

[More work from Vista](https://github.com/vistabylara-dev)
