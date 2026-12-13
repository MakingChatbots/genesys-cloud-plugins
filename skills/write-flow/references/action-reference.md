# Action Reference

All actions are created via `scripting.factories.archFactoryActions` (aliased as `actionFactory` below).

Every factory method has the shape `addAction[ActionType](container, name?, ...shortcuts)`:

- `container` is a state, a task, or an action output (`decision.outputYes`, `loop.outputLoop`, `menu.getOutputByName("Billing", true)`, …). Never `something.outputSequence` — that property does not exist.
- `name` is the label shown in Architect. It is optional, but always pass one: the generated names are not helpful.
- The remaining parameters are shortcuts for the action's most common settings. Everything else is set on the returned action's properties, which are value objects with `setExpression(...)` / `setLiteral...(...)` methods — not plain assignable fields.

In the snippets, `container` is any of the container types above and `flow` is the flow object. Each snippet declares the variables it uses with `flow.addVariable(...)`: a variable that is only read in an expression is not created for you, so declare it before copying a snippet. When you combine snippets, declare each variable once: the Decision and UpdateData snippets both declare `Flow.Greeting`, for example.

## Voice Actions

Audio parameters named `...TTS` take plain text; the SDK wraps it in `ToAudioTTS()`.

### PlayAudio (TTS)
```typescript
flow.addVariable("Flow.CustomerName", flow.dataTypes.string);

const play = actionFactory.addActionPlayAudio(container, "Welcome", "Welcome to our service!");

// Or set / change the audio afterwards
play.audio.setDefaultCaseLiteralTTS("Welcome to our service!");
play.audio.setDefaultCaseExpression('ToAudioTTS(Append("Hello ", Flow.CustomerName))');
```

### TransferToAcd (Queue Transfer)
```typescript
const transfer = actionFactory.addActionTransferToAcd(
    container,
    "Transfer to Sales",
    "Transferring you to Sales.", // pre-transfer audio, voice flows only
);
await transfer.setLiteralByQueueNameAsync("Sales Queue"); // async — looks up the queue

// The action continues on this path if the transfer fails
actionFactory.addActionDisconnect(transfer.outputFailure, "Disconnect");
```
In email and message flows omit the pre-transfer audio argument.

### TransferToNumber
```typescript
const transfer = actionFactory.addActionTransferToNumber(
    container,
    "Transfer to Reception",
    "Transferring you now.",
    "+15551234567",
);

// Or set the number afterwards
transfer.targetNumber.setLiteralString("+15551234567");
```

### TransferToUser
```typescript
const transfer = actionFactory.addActionTransferToUser(container, "Transfer to Jane");
await transfer.targetUser.setLiteralByUserNameAsync("Jane Doe"); // async — looks up the user
```

### CollectInput (Collect DTMF)
```typescript
flow.addVariable("Flow.AccountNumber", flow.dataTypes.string);

const input = actionFactory.addActionCollectInput(
    container,
    "Get Account Number",
    "Please enter your account number, followed by the hash key.",
    "Flow.AccountNumber", // variable that receives the digits
    3000,                 // inter-digit timeout (ms)
    5000,                 // no-entry timeout (ms)
);
input.setDigitsRange(4, 8, "#"); // min digits, max digits, terminating key
// or: input.setDigitsExact(4);

actionFactory.addActionPlayAudio(input.outputSuccess, "Thanks", "Thank you.");
actionFactory.addActionPlayAudio(input.outputFailure, "No Input", "We did not get that.");
```

### CreateCallback
```typescript
flow.addVariable("Flow.CustomerName", flow.dataTypes.string);

const callback = actionFactory.addActionCreateCallback(container, "Create Callback");
await callback.queue.setLiteralByQueueNameAsync("Callback Queue"); // async — looks up the queue
callback.callbackNumber.setExpression("ToPhoneNumber(Call.Ani)");
callback.calleeName.setExpression("Flow.CustomerName");
```
Call flows only: the SDK rejects it in a workflow ("'CreateCallbackAction' cannot be used in flows of type 'workflow'").

### JumpToMenu
```typescript
actionFactory.addActionJumpToMenu(container, "Back to Menu", menuObject);
```

## Chat / Message / Email Actions

### SendResponse
```typescript
const response = actionFactory.addActionSendResponse(container, "Reply");
response.messageBody.setExpression('"Hello! How can I help?"');
```
The expression value must be a quoted string inside the expression (double quotes inside single quotes).

### SendAutoReply (Email)
```typescript
const reply = actionFactory.addActionSendAutoReply(container, "Auto Reply");
reply.messageBody.setExpression('"Thank you for your email. We will respond shortly."');
```
An auto reply answers the inbound email, so there is no subject to set. `reply.from`, `reply.replyTo`, `reply.cc` and `reply.bcc` are email address values set with `setExpression(...)`; leave them alone to use the defaults.

## Digital Bot Actions

### Communicate
```typescript
const comm = actionFactory.addActionCommunicate(container, "Greeting");
comm.communication.setExpression('"Hello! How can I help?"');
```
Note: use quoted strings inside the expression, NOT `ToAudioTTS()`.

### DigitalMenu
```typescript
const menu = actionFactory.addActionDigitalMenu(container, "Main Menu");
menu.question.setExpression('"Choose an option:"');
menu.addChoice("Option A");
menu.addChoice("Option B");

// Each choice is an output — pass `true` because the output is dynamic
const optionA = menu.getOutputByName("Option A", true);
actionFactory.addActionCommunicate(optionA, "Chose A", '"You chose A."');
```

### ExitBotFlow
```typescript
actionFactory.addActionExitBotFlow(container, "Exit");
```

## Flow Control Actions

### Decision (Branch)
```typescript
flow.addVariable("Flow.IsVip", flow.dataTypes.boolean);
flow.addVariable("Flow.Greeting", flow.dataTypes.string);

const decision = actionFactory.addActionDecision(
    container,
    "Is VIP?",
    "Flow.IsVip == true", // boolean expression
);
actionFactory.addActionUpdateData(decision.outputYes, "VIP Greeting")
    .addUpdateDataStatement(flow.dataTypes.string, "Flow.Greeting", '"Welcome back!"');
actionFactory.addActionUpdateData(decision.outputNo, "Standard Greeting")
    .addUpdateDataStatement(flow.dataTypes.string, "Flow.Greeting", '"Hello!"');
```
Actions added to `container` after the decision run once either branch finishes (unless the branch ends the flow or jumps away).

### Switch
```typescript
flow.addVariable("Flow.Tier", flow.dataTypes.string);
flow.addVariable("Flow.Discount", flow.dataTypes.integer);

const sw = actionFactory.addActionSwitch(
    container,
    "Tier Switch",
    'If(IsSet(Flow.Tier), Lower(Flow.Tier), "")', // expression to evaluate; Lower fails on NOT_SET
    ['"gold"', '"silver"'], // one case expression per output
);
actionFactory.addActionUpdateData(sw.outputs[0], "Gold")
    .addUpdateDataStatement(flow.dataTypes.integer, "Flow.Discount", "20");
actionFactory.addActionUpdateData(sw.outputs[1], "Silver")
    .addUpdateDataStatement(flow.dataTypes.integer, "Flow.Discount", "10");
actionFactory.addActionUpdateData(sw.outputDefault, "Other")
    .addUpdateDataStatement(flow.dataTypes.integer, "Flow.Discount", "0");
```
`sw.outputs` lists the cases in order (`outputs[0]` is Case 1), then Default last. Use `sw.outputDefault` for Default rather than counting to the end.

### UpdateData (set a variable)
```typescript
import type { ArchVariableInteger } from "purecloud-flow-scripting-api-sdk-javascript";

flow.addVariable("Flow.Greeting", flow.dataTypes.string);
const attempts = flow.addVariable("Flow.Attempts", flow.dataTypes.integer) as ArchVariableInteger;
attempts.initialValue.setLiteralInt(0); // read before it is first assigned, so it needs a starting value

const update = actionFactory.addActionUpdateData(container, "Set Greeting");
update.addUpdateDataStatement(flow.dataTypes.string, "Flow.Greeting", '"Hello"'); // string values need expression quotes
update.addUpdateDataStatement(flow.dataTypes.integer, "Flow.Attempts", "Flow.Attempts + 1");
```
One action can hold several statements. The data type must match the variable's type. This is the only way to assign a variable — there is no `SetVariable` action.

### ChangeState
```typescript
actionFactory.addActionChangeState(state, "Go to Next State", stateObject);
```
The container must be a state or an action output, not a task.

### JumpToTask
```typescript
actionFactory.addActionJumpToTask(container, "Jump Name", taskObject);
```

### Loop
```typescript
import type { ArchVariableInteger } from "purecloud-flow-scripting-api-sdk-javascript";

flow.addVariable("Flow.Index", flow.dataTypes.integer);
const total = flow.addVariable("Flow.Total", flow.dataTypes.integer) as ArchVariableInteger;
total.initialValue.setLiteralInt(0); // read before it is first assigned, so it needs a starting value

const loop = actionFactory.addActionLoop(
    container,
    "Repeat 3 Times",
    "Flow.Index", // integer variable holding the current index (0-based)
    "3",          // loop count, as an expression
);

// Actions inside the loop go on its `outputLoop` path
actionFactory.addActionUpdateData(loop.outputLoop, "Add Index")
    .addUpdateDataStatement(flow.dataTypes.integer, "Flow.Total", "Flow.Total + Flow.Index");
```
`loop.loopCount` and `loop.currentIndex` are read-only value objects, not assignable numbers: change them with `loop.loopCount.setLiteralInt(3)` or `loop.loopCount.setExpression("Flow.Count")`.

### Disconnect
```typescript
actionFactory.addActionDisconnect(container, "Disconnect");
```

### EndWorkflow
```typescript
actionFactory.addActionEndWorkflow(container, "End");
```

## Data Actions

### CallData (Data Action)
```typescript
flow.addVariable("Flow.CustomerId", flow.dataTypes.string);
flow.addVariable("Flow.CustomerName", flow.dataTypes.string);
flow.addVariable("Flow.LookupResult", flow.dataTypes.string);

const dataAction = actionFactory.addActionCallData(container, "Look Up Customer");
await dataAction.setDataActionByNameAsync("Get Customer", undefined, "My Integration"); // action name, callback, category (integration) name

// Inputs and outputs are named after the data action's contract
dataAction.dataActionInputs.getNamedValueByName("customerId").value.setExpression("Flow.CustomerId");
dataAction.dataActionOutputsSuccess.getNamedValueByName("name").value.setVariable("Flow.CustomerName");

actionFactory.addActionUpdateData(dataAction.outputSuccess, "Found")
    .addUpdateDataStatement(flow.dataTypes.string, "Flow.LookupResult", '"found"');
actionFactory.addActionUpdateData(dataAction.outputFailure, "Failed")
    .addUpdateDataStatement(flow.dataTypes.string, "Flow.LookupResult", '"failed"');
actionFactory.addActionUpdateData(dataAction.outputTimeout, "Timed Out")
    .addUpdateDataStatement(flow.dataTypes.string, "Flow.LookupResult", '"timeout"');
```

## Finding other actions and settings

The SDK has many more actions than are listed here. To find one, or to see what an action can be configured with, search the typings in the user's project rather than guessing a name:

```bash
grep -n "addAction" node_modules/purecloud-flow-scripting-api-sdk-javascript/types.d.ts
grep -n "class ArchActionCollectInput" -A 40 node_modules/purecloud-flow-scripting-api-sdk-javascript/types.d.ts
```

If a name is not in `types.d.ts`, it does not exist. The typecheck in step 4 of the skill catches this before deploying.
