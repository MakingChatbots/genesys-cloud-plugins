# Example: Inbound Email Flow

Email flow with auto-reply and queue transfer.

```typescript
import type { ArchitectScripting } from "purecloud-flow-scripting-api-sdk-javascript";

export async function buildFlow(scripting: ArchitectScripting) {
    const { archFactoryFlows, archFactoryActions } = scripting.factories;

    const flow = await archFactoryFlows.createFlowInboundEmailAsync(
        "Example Email Flow",
        "Simple email handling flow",
    );

    // "Initial State" (ArchState) is auto-created as the startup object
    const initialState = flow.startUpObject;

    // Send auto-reply. It answers the inbound email, so there is no subject to set.
    const autoReply = archFactoryActions.addActionSendAutoReply(initialState, "Auto Reply");
    autoReply.messageBody.setExpression(
        '"Thank you for your email. We have received it and will respond shortly."',
    );

    // Transfer to email queue
    const transfer = archFactoryActions.addActionTransferToAcd(initialState, "Transfer to Queue");
    await transfer.setLiteralByQueueNameAsync("Email Support Queue");

    return await flow.checkInAsync();
}
```
