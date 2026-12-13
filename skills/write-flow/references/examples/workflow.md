# Example: Workflow

Automated workflow that takes an order total as an input, decides whether the order needs a manual review, and returns the decision as an output. Workflows are not attached to a call, so `Call.*` variables and call actions (transfers, `CreateCallback`, `PlayAudio`) are not available: data arrives through flow inputs and leaves through flow outputs.

```typescript
import type {
    ArchitectScripting,
    ArchVariableString,
} from "purecloud-flow-scripting-api-sdk-javascript";

export async function buildFlow(scripting: ArchitectScripting) {
    const { archFactoryFlows, archFactoryActions } = scripting.factories;

    const flow = await archFactoryFlows.createFlowWorkflowAsync(
        "Example Workflow",
        "Flags high-value orders for manual review",
    );

    // "Initial State" (ArchState) is auto-created as the startup object
    const initialState = flow.startUpObject;

    // Input: passed in by whatever launches the workflow
    const orderTotal = flow.addVariable(
        "Flow.OrderTotal",
        flow.dataTypes.integer,
        "Order total in pence",
    );
    orderTotal.isInput = true;

    // Output: returned to the launcher. Cast to the concrete type to reach initialValue.
    const outcome = flow.addVariable(
        "Flow.Outcome",
        flow.dataTypes.string,
        "Either 'approved' or 'needs_review'",
    ) as ArchVariableString;
    outcome.isOutput = true;
    outcome.initialValue.setLiteralString("approved");

    // Branch on the input
    const isHighValue = archFactoryActions.addActionDecision(
        initialState,
        "High Value?",
        "IsSet(Flow.OrderTotal) and Flow.OrderTotal > 50000", // a launcher may leave the input out
    );

    // Assign a variable during the flow with UpdateData
    archFactoryActions
        .addActionUpdateData(isHighValue.outputYes, "Flag for Review")
        .addUpdateDataStatement(flow.dataTypes.string, "Flow.Outcome", '"needs_review"');

    // Both branches rejoin here
    archFactoryActions.addActionEndWorkflow(initialState, "End");

    return await flow.checkInAsync();
}
```
