# Example: Inbound Call Flow (IVR)

Simple IVR with a welcome message, a starting menu with 3 choices, and queue transfers.

```typescript
import type { ArchitectScripting } from "purecloud-flow-scripting-api-sdk-javascript";

export async function buildFlow(scripting: ArchitectScripting) {
    const { archFactoryFlows, archFactoryActions, archFactoryMenus } = scripting.factories;

    const flow = await archFactoryFlows.createFlowInboundCallAsync(
        "Example IVR Menu",
        "Simple IVR with Sales/Support/Billing options",
    );

    // Played once when the call arrives, before the starting menu
    flow.initialAudio.setDefaultCaseLiteralTTS("Thank you for calling.");

    // Create the menu and make it the flow's starting object (last argument)
    const mainMenu = archFactoryMenus.addMenu(
        flow,
        "Top Menu",
        "Press 1 for Sales, 2 for Support, or 3 for Billing.",
        true,
    );

    // Choices that transfer straight to a queue
    const sales = archFactoryMenus.addMenuTransferToAcd(
        mainMenu,
        "Sales",
        1,
        "Transferring you to Sales.",
    );
    await sales.actionTransferToAcd.targetQueue.setLiteralByQueueNameAsync("Sales Queue");

    const support = archFactoryMenus.addMenuTransferToAcd(
        mainMenu,
        "Support",
        2,
        "Transferring you to Support.",
    );
    await support.actionTransferToAcd.targetQueue.setLiteralByQueueNameAsync("Support Queue");

    // A choice that runs a task, for anything more than a single transfer
    const billing = archFactoryMenus.addMenuTask(mainMenu, "Billing", 3);
    const billingTask = billing.actionTask.task;

    archFactoryActions.addActionPlayAudio(
        billingTask,
        "Billing Notice",
        "Calls to our billing team are recorded.",
    );
    const billingTransfer = archFactoryActions.addActionTransferToAcd(
        billingTask,
        "Transfer to Billing",
        "Transferring you to Billing.",
    );
    await billingTransfer.setLiteralByQueueNameAsync("Billing Queue");

    // The task carries on here if the transfer fails
    archFactoryActions.addActionPlayAudio(
        billingTask,
        "Transfer Failed",
        "Sorry, we could not connect you. Please try again later.",
    );
    archFactoryActions.addActionDisconnect(billingTask, "Disconnect");

    return await flow.checkInAsync();
}
```

Key points:
- **Menu choices are factory calls**, not methods on the menu: `archFactoryMenus.addMenuTransferToAcd(menu, name, dtmf, preTransferTTS)`, `addMenuTask(menu, name, dtmf)`, `addMenuDisconnect(menu, name, dtmf)`.
- **A transfer choice owns its action**: configure the queue through `choice.actionTransferToAcd`.
- **A task choice owns a task**: add actions to `choice.actionTask.task`.
- **Audio parameters take plain text** — the SDK wraps it in `ToAudioTTS()`.
- **Failed-transfer audio is optional.** This example publishes with one warning per transfer: "The main sequence for 'Failed Transfer Audio' has no audio set". To set it, use `transfer.failureTransferAudio.setDefaultCaseLiteralTTS("Sorry, we could not connect you.")` (on a menu choice, `choice.actionTransferToAcd.failureTransferAudio`).
- To start the flow in a task instead of a menu, use `archFactoryTasks.addTask(flow, "Name", true)`.
