# Example: Inbound Message Flow (SMS)

SMS/messaging flow with auto-reply and queue transfer.

```typescript
import type { ArchitectScripting } from "purecloud-flow-scripting-api-sdk-javascript";

export async function buildFlow(scripting: ArchitectScripting) {
    const { archFactoryFlows, archFactoryActions } = scripting.factories;

    const flow = await archFactoryFlows.createFlowInboundShortMessageAsync(
        "Example SMS Flow",
        "Simple SMS auto-reply and queue routing",
    );

    // "Initial State" (ArchState) is auto-created as the startup object
    const initialState = flow.startUpObject;

    // Send auto-reply message
    const reply = archFactoryActions.addActionSendResponse(initialState, "Auto Reply");
    reply.messageBody.setExpression(
        '"Thank you for your message. An agent will respond to you shortly."',
    );

    // Transfer to messaging queue
    const transfer = archFactoryActions.addActionTransferToAcd(initialState, "Transfer to Queue");
    await transfer.setLiteralByQueueNameAsync("SMS Support Queue");

    return await flow.checkInAsync();
}
```
