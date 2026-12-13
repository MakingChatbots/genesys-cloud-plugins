---
name: write-flow
description: Write and deploy Genesys Cloud Architect flows as TypeScript using the Architect Scripting SDK. Guides Claude to produce correct flow code that typechecks and deploys.
trigger:
  - write a flow
  - create a flow
  - build a flow
  - architect flow
  - inbound call flow
  - inbound email flow
  - inbound message flow
  - IVR flow
  - email flow
  - test a bot flow
  - test bot flow
  - SMS flow
  - workflow flow
  - bot flow
  - digital bot flow
  - deploy a flow
---

# Write & Deploy Architect Flows

Create Genesys Cloud Architect flows as TypeScript, typecheck them, and deploy them via the `deploy_flow` MCP tool.

## Prerequisites

The user's project must have the Architect Scripting SDK installed for type checking:

```bash
npm install --save-dev purecloud-flow-scripting-api-sdk-javascript
```

## Deploy only (existing flow file)

If the user already has a flow file and just wants to deploy it, skip straight to **step 5** — call the `deploy_flow` MCP tool with the file path. Only fall back to steps 1–4 if deployment fails or the user asks for help writing/fixing the flow.

## Workflow

### 1. Understand the requirement

Ask the user:
- **Flow type**: inbound call, bot flow, digital bot flow, inbound email, inbound message (SMS), or workflow
- **What it should do**: routing, menus, greetings, queue transfers, data lookups, etc.
- **Flow name**: what to name the flow in Architect

Only ask about queue names if the user's description involves queue transfers. Not every flow routes to a queue. When the user does name a queue, confirm it exists with the `find_queue` MCP tool before writing the flow, and use the exact queue name it returns in the transfer action.

### 2. Read the relevant references

Before writing any flow code, read these reference files from this skill:

1. **Always read**: `references/sdk-patterns.md` — core SDK patterns and the `buildFlow` contract
2. **Always read**: `references/gotchas.md` — SDK quirks that cause silent failures
3. **Always read**: `references/action-reference.md` — available action types
4. **Read when the flow uses expressions**: `references/expression-reference.md` — expression language syntax, functions, operators, data types, and common patterns. Read this whenever the flow involves conditional logic, dynamic text, variable manipulation, date/time calculations, or any `setExpression()` / expression property usage.
5. **Read the matching example** from `references/examples/`:
   - `bot-flow.md` — bot flow with NLU intent detection, slot filling, and testing
   - `digital-bot-flow.md` — digital bot with menu, free-text fallback, and exit
   - `inbound-call.md` — IVR with menus and queue transfers
   - `inbound-email.md` — auto-reply and queue transfer
   - `inbound-message.md` — SMS auto-reply and queue transfer
   - `workflow.md` — workflow with input and output variables, a decision and UpdateData

### 3. Write the flow file

Write a TypeScript file in the user's project that exports a `buildFlow` function:

```typescript
import type { ArchitectScripting } from "purecloud-flow-scripting-api-sdk-javascript";

export async function buildFlow(scripting: ArchitectScripting) {
    const { archFactoryFlows, archFactoryActions } = scripting.factories;

    const flow = await archFactoryFlows.createFlowInboundCallAsync(
        "Flow Name",
        "Flow Description",
    );

    // Build the flow...

    return await flow.checkInAsync();
}
```

**Rules:**
- The function receives the SDK as a parameter — never `require()` the SDK in the flow file
- Only use `import type` from the SDK (stripped at runtime)
- Always end with `return await flow.checkInAsync()` (or `publishAsync()`) to save the flow and hand it back to the deploy runner. Some errors appear only at publish (see "Publish-only errors" in `references/gotchas.md`), so publish a new flow at least once before calling it done
- Use the exact patterns from the reference docs — the SDK is quirky

### 4. Typecheck

Run the TypeScript compiler against the flow file directly, so the check does not depend on the user's `tsconfig.json` (the project may not have one). `-p typescript` makes npx run the real compiler even when the project has no `typescript` dependency (a bare `npx tsc` would fetch the unrelated `tsc` package instead):

```bash
npx -p typescript tsc --ignoreConfig --noEmit --strict --moduleResolution bundler --module ES2022 --target ES2022 --allowImportingTsExtensions --skipLibCheck path/to/flow.ts
```

`--ignoreConfig` depends on the TypeScript version, and neither form works on both sides of 6.0:
- **TypeScript 6.0 and later** need it whenever the project has a `tsconfig.json`. Without it `tsc` stops with `TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline`.
- **TypeScript 5.x and earlier** reject it with `TS5023: Unknown compiler option '--ignoreConfig'`. If you see that error, run the same command without the flag.

Neither error says anything about the flow code — adjust the flag and re-run.

`--skipLibCheck` is required because the SDK's own `types.d.ts` has internal errors (duplicate identifiers, missing type references). Without it, `tsc` fails on the SDK — not on your flow code.

Fix any errors before deploying.

### 5. Deploy

If the user has named the org they expect to deploy to (e.g. "deploy this to our dev org"), call the `org_details` MCP tool first and check that the connected org matches. If it doesn't, or you can't tell, stop and tell the user which org the server is connected to (name and shortName) instead of deploying. The server deploys to whichever org its OAuth client belongs to.

Use the `deploy_flow` MCP tool:

```
Tool: deploy_flow
Input: { "flowFile": "./path/to/flow.ts" }
```

The tool spawns an isolated process that:
1. Starts an authenticated SDK session using the plugin's Genesys credentials
2. Imports the flow file and calls `buildFlow(scripting)`
3. Returns a JSON result describing the outcome

The result is structured, not a log dump:

```json
{
  "status": "published",
  "flowId": "…",
  "flowName": "…",
  "flowType": "bot",
  "flowUrl": "https://apps.…/architect/#/bot/flows/…",
  "replacedFlowId": "…",
  "validation": { "errors": [], "warnings": [] },
  "sdkVersion": "0.71.2",
  "durationMs": 12345
}
```

- `status` is `published`, `checked_in`, `saved` (created but still checked out — the flow file returned without calling `checkInAsync`/`publishAsync`) or `failed`.
- `replacedFlowId` is the id of a same-name flow the SDK deleted before creating this one (see "Re-creating Existing Flows" in `references/sdk-patterns.md`). When it is set, **the flow id has changed** — use the new `flowId` everywhere from now on. `null` means nothing was replaced.
- `validation.errors` and `validation.warnings` come from `validateAsync()` on the returned flow. Address errors before testing; warnings are usually safe to leave.
- The SDK log is omitted on success. Pass `"verbose": true` to include it.

On failure the result starts with `error` (the runner's first error) and `diagnosis` (the SDK's own error lines, which usually name the object and the reason), followed by the same fields and the full `log`. Read `error` and `diagnosis` first; the SDK has three error channels (logging callback, TRACE lines, HTTP errors) and the deploy runner captures all of them into the log.

**Bot flows — publish before testing:** The `deploy_flow` tool checks in the flow but does not publish it (the result's `status` says which happened). To test a bot flow or digital bot flow with the `test_bot_flow` tool (step 6), the flow must be published first. Replace `flow.checkInAsync()` with `flow.publishAsync()` in the `buildFlow` function — do not call both, because `checkInAsync` releases the lock and `publishAsync` will fail with a 409:

```typescript
return await flow.publishAsync();
```

### 6. Test (bot flows and digital bot flows)

After deploying and publishing a bot flow or digital bot flow, test it using the `test_bot_flow` MCP tool with the `flowId` from the deploy result (check that `status` is `published` first).

**Start a session:**
```
Tool: test_bot_flow
Input: { "flowId": "<flow-id-from-deploy>" }
```

The tool returns the bot's opening messages and a `sessionId`. Each turn includes `nextActionType`:
- `WaitForInput` — the bot is waiting for a user message
- `Disconnect` / `Exit` — the conversation has ended

**Send a message:**
```
Tool: test_bot_flow
Input: { "sessionId": "<session-id>", "message": "Billing" }
```

Walk through the flow's conversation paths to verify the bot responds correctly. If the bot behaves unexpectedly, update the flow file, re-deploy, re-publish, and test again.
