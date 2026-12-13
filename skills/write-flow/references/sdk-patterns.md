# Architect Scripting SDK Patterns

## SDK Namespaces

The SDK object (`scripting`) has these namespaces:

```typescript
scripting.environment   // archSession, org info
scripting.factories     // archFactoryFlows, archFactoryActions, archFactoryMenus, archFactoryStates, archFactoryTasks
scripting.enums         // archEnums (constants, flow types, locations)
scripting.services      // archLogging
scripting.dataTypes     // data type definitions
scripting.languages     // language support
```

## The `buildFlow` Contract

Every flow file must export this function:

```typescript
import type { ArchitectScripting } from "purecloud-flow-scripting-api-sdk-javascript";

export async function buildFlow(scripting: ArchitectScripting) {
    const { archFactoryFlows, archFactoryActions } = scripting.factories;

    const flow = await archFactoryFlows.createFlowInboundCallAsync(
        "My Flow Name",
        "Description of the flow",
    );

    // Build the flow logic...

    return await flow.checkInAsync();
}
```

- The SDK instance is passed as a parameter — never `require()` it
- Only use `import type` from the SDK package
- The deploy runner handles authentication and session management
- Return `await flow.checkInAsync()` — this saves the flow and returns the flow object, which the deploy runner uses to run `validateAsync()` and to report the flow's id, name, type and URL in the deploy result

## Flow Creation Methods

| Flow Type | Factory Method |
|-----------|----------------|
| Inbound Call | `archFactoryFlows.createFlowInboundCallAsync(name, description)` |
| Inbound Chat | `archFactoryFlows.createFlowInboundChatAsync(name, description)` |
| Inbound Email | `archFactoryFlows.createFlowInboundEmailAsync(name, description)` |
| Inbound Message (SMS) | `archFactoryFlows.createFlowInboundShortMessageAsync(name, description)` |
| Workflow | `archFactoryFlows.createFlowWorkflowAsync(name, description)` |
| Bot | `archFactoryFlows.createFlowBotAsync(name, description)` |
| Digital Bot | `archFactoryFlows.createFlowDigitalBotAsync(name, description)` |

All return a Promise that resolves to the flow object. Bot flows and digital bot flows accept an optional `nluCreationData` parameter for NLU intent training — see the bot-flow and digital-bot-flow examples.

## Initial State / Startup Object

Every flow has a `startUpObject` where execution begins:

```typescript
const initialState = flow.startUpObject;
```

Actions are added by passing a container — a state, a task, or an action output such as `decision.outputYes` — as the first argument of an action factory method. There is no `outputSequence` property in the typings; see gotchas.

The type of `startUpObject` depends on the flow type:

| Flow type | `startUpObject` |
|-----------|-----------------|
| Inbound email, inbound message, inbound chat, workflow | `ArchState` ("Initial State") |
| Bot, digital bot | the bot's starting state ("Initial Greeting") |
| Inbound call | `ArchTask \| ArchMenu \| null`. It is `null` when the flow is created: no menu or task exists. Set it by passing `true` as the last argument of `archFactoryMenus.addMenu(...)` or `archFactoryTasks.addTask(...)` |

## Variables

Create variables with `flow.addVariable(name, dataType, description)`. The name includes its scope prefix (`Flow.`), and the data type comes from `flow.dataTypes`.

```typescript
import type {
    ArchVariableBoolean,
    ArchVariableInteger,
    ArchVariableString,
} from "purecloud-flow-scripting-api-sdk-javascript";

const nameVar = flow.addVariable(
    "Flow.CustomerName",
    flow.dataTypes.string,
    "Name of the customer",
) as ArchVariableString;
nameVar.initialValue.setLiteralString("Guest");

const countVar = flow.addVariable(
    "Flow.AttemptCount",
    flow.dataTypes.integer,
) as ArchVariableInteger;
countVar.initialValue.setLiteralInt(0);

const isVipVar = flow.addVariable(
    "Flow.IsVip",
    flow.dataTypes.boolean,
) as ArchVariableBoolean;
isVipVar.initialValue.setLiteralFalse();
```

- `addVariable` is typed as returning `ArchBaseVariable`, which has no `initialValue`. Cast to the concrete class (`ArchVariableString`, `ArchVariableInteger`, `ArchVariableBoolean`, …) to set one. To remove an initial value again, call `initialValue.setNoValue()`.
- There are no per-type helpers: `addVariableString`, `addVariableInteger`, `addVariableBoolean` and `setDefaultValueAs*` do not exist.
- Set a variable's value during the flow with an `UpdateData` action (see the action reference). There is no `SetVariable` action.

### Flow inputs and outputs

```typescript
nameVar.isInput = true;   // the caller of this flow passes the value in

const outcomeVar = flow.addVariable("Flow.Outcome", flow.dataTypes.string);
outcomeVar.isOutput = true; // returned to the caller when the flow exits
```

An input variable's initial value must be a literal: `initialValue.setExpression(...)` throws "cannot be an expression" on an input variable. Use `setLiteralString` / `setLiteralInt` / `setLiteralTrue` / `setLiteralFalse`.

Common built-in variables: `Call.Ani` (caller's phone), `Call.CalledAddress` (dialed number). These exist only in call flows.

## Menus (IVR / DTMF)

Menus exist only in call flows. A menu is created with `archFactoryMenus.addMenu`, and each DTMF choice is its own menu object created by an `addMenu*` factory method with the menu as its parent. The audio parameters take plain text, which the SDK wraps in `ToAudioTTS()`.

```typescript
const { archFactoryMenus } = scripting.factories;

// Last argument `true` makes this menu the flow's starting object
const menu = archFactoryMenus.addMenu(
    flow,
    "Top Menu",
    "Press 1 for Sales, or 2 for Support.",
    true,
);

// Choice that transfers straight to a queue
const sales = archFactoryMenus.addMenuTransferToAcd(
    menu,
    "Sales",
    1,
    "Transferring you to Sales.",
);
await sales.actionTransferToAcd.targetQueue.setLiteralByQueueNameAsync("Sales Queue");

// Choice that runs a task, for anything more than a single transfer
const support = archFactoryMenus.addMenuTask(menu, "Support", 2);
const supportTask = support.actionTask.task;
archFactoryActions.addActionPlayAudio(supportTask, "Support Hours", "Support is open nine to five.");
archFactoryActions.addActionJumpToMenu(supportTask, "Back to Menu", menu);

archFactoryMenus.addMenuDisconnect(menu, "Goodbye", 9);
```

Other choice types follow the same shape: `addMenuTransferToNumber`, `addMenuTransferToUser`, `addMenuTransferToFlow`, `addMenuSubMenu`, `addMenuJumpToMenu`, `addMenuJumpToTask`, `addMenuRepeatMenu`, `addMenuPreviousMenu`.

There is no `menu.addMenuChoice(...)`, `menu.setMenuPromptByText(...)` or `choice.outputSequence`. To change a menu's prompt after creating it, use `menu.audio.setDefaultCaseLiteralTTS("...")`.

## States (Reusable Segments)

```typescript
const { archFactoryStates } = scripting.factories;

const state = archFactoryStates.addState(flow, "MyState");
// Add actions by passing `state` as the container

// Jump to the state from another state (or from an action output inside one)
archFactoryActions.addActionChangeState(flow.startUpObject, "Go to MyState", state);
```

States exist in flows that extend `ArchBaseFlowWorkflow` (email, message, workflow, bot flows) — not in call flows.

## Reusable Tasks

```typescript
const { archFactoryTasks } = scripting.factories;

const task = archFactoryTasks.addTask(flow, "My Task");
// Add actions by passing `task` as the container

// Jump to task from elsewhere
archFactoryActions.addActionJumpToTask(someContainer, "jump", task);
```

For circular references (task A → task B → task A), create all tasks as empty shells first, then populate them with actions.

## User Input Settings (Bot Flows)

Bot flows and digital bot flows have `flow.userInputSettings` for controlling UX behaviour during slot and intent collection:

```typescript
const userInput = flow.userInputSettings;

// Remove the default "Sorry." prefix from no-match messages
userInput.noMatchApology.setExpression('""');

// Limit no-match retries before outputMaxNoMatches fires
userInput.noMatchesMax.setLiteralInt(3);

// Limit no-input retries
userInput.noInputsMax.setLiteralInt(3);
```

These are on the flow object directly (`flow.userInputSettings`), not on `flow.botFlowSettings`.

## Expression Functions

Useful Architect expression functions for building dynamic text:

- `Append("part1", variable, "part2")` — string concatenation
- `ToInt(Slot.Name)` — convert a slot value to integer for numeric comparison
- `ToString(variable)` — convert to string

## Async Operations

Always `await` these:
- Flow creation (`createFlow*Async`)
- Flow save (`checkInAsync`)
- Flow publish (`publishAsync`)
- Queue lookup (`setLiteralByQueueNameAsync`)
- User lookup (`setLiteralByUserNameAsync`)
- Data action lookup (`setDataActionByNameAsync`)
- Flow info lookup (`getFlowInfoByFlowNameAsync`)

## Flow Lifecycle

1. **Create in-memory**: `archFactoryFlows.createFlow*Async()`
2. **Build logic**: add variables, states, actions, menus
3. **Save**: `flow.checkInAsync()` — saves to Genesys Cloud and unlocks
4. **Publish** (optional): `flow.publishAsync()` — makes flow live

## Re-creating Existing Flows

`createFlow*Async` will delete an existing flow with the same name before creating. This requires `architect:flow:delete` permission. If the flow is referenced by another flow, delete the dependent flow first.

Because the flow is deleted and recreated, **its id changes on every deploy**. The `deploy_flow` result reports the deleted flow's id as `replacedFlowId`; when it is non-null, replace any stored flow id (e.g. for `test_bot_flow`) with the new `flowId`.
