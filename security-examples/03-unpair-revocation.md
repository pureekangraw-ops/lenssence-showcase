# 3. Unpair reports what actually happened

The extension distinguishes confirmed server-side revocation from an offline or failed revoke. Clearing local state alone is not proof that a remote credential has been revoked.

Source: `packages/extension/src/background/service-worker.js`, lines 803–841 in the DevKit 1.2.0 archive.

```js
          const hadToken = Boolean(cfg.token);
          let revokedOnServer = false;
          let revokeError = null;
          let revokeStatus = null;
          if (hadToken) {
            try {
              const r = await fetch(`${httpUrl}/pair/revoke`, {
                method: 'POST',
                headers: { Authorization: `Bearer ${cfg.token}` },
              });
              revokeStatus = r.status;
              if (r.ok) {
                revokedOnServer = true;
              } else if (r.status === 401) {
                revokeError = 'Server returned HTTP 401 (token was not accepted for revocation — it may already be revoked or be an unrecognized legacy bridgeToken)';
              } else {
                revokeError = `Server returned HTTP ${r.status} while revoking token`;
              }
            } catch {
              revokeError = 'Could not reach server to revoke token';
            }
          }
          await chrome.storage.local.set({ mcpConfig: { ...cfg, token: '', pairingId: '', explicit: false } });
          await refreshEntitlement(true);
          await connectMcpBridge(true);
          if (!hadToken) {
            sendResponse({ ok: true, nothingToRevoke: true, revokedOnServer: false, status: mcpState.status });
          } else if (revokedOnServer) {
            sendResponse({ ok: true, revokedOnServer: true, status: mcpState.status });
          } else {
            sendResponse({
              ok: false,
              localCleared: true,
              revokedOnServer: false,
              serverStatus: revokeStatus,
              status: mcpState.status,
              error: `${revokeError}. Local token was cleared, but run "lenssence-pro revoke --all" on the server to ensure access is revoked.`,
            });
          }
```

[Back to Showcase](../README.md)
