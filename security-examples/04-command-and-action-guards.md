# 4. Packaged commands and destructive action confirmation

The bridge rejects commands outside its packaged allowlist. Actions classified as destructive require an explicit confirmation flag before execution. This is a guardrail, not a guarantee that classification can detect every risky action.

Source: `packages/extension/src/background/service-worker.js`, lines 404–410 in the DevKit 1.3.0 archive.

```js
    if (msg.method === 'tab.command') {
      const { tabId, command } = msg.params || {};
      const cmdType = command && typeof command === 'object' ? command.type : null;
      if (!ALLOWED_BRIDGE_COMMANDS.has(cmdType)) {
        reply(false, `Command not permitted: ${String(cmdType).slice(0, 60)}`);
        return;
      }
```
Source: `packages/extension/src/content/executor.js`, lines 304–323 in the DevKit 1.3.0 archive.

```js
    const isSubmitOp = action === 'SUBMIT' || (action === 'FILL' && Boolean(options.submit));
    if (
      (action === 'CLICK' ||
        action === 'OPEN' ||
        isSubmitOp ||
        action === 'NEXT' ||
        action === 'PREVIOUS' ||
        action === 'EXPAND' ||
        action === 'COLLAPSE') &&
      isDestructiveTarget(el, inspection, isSubmitOp) &&
      !options.confirmDestructive
    ) {
      return {
        ok: false,
        executed: false,
        status: 'CONFIRMATION_REQUIRED',
        action: inspection,
        error: 'Destructive action requires confirmDestructive=true',
      };
    }
```

[Back to Showcase](../README.md)
