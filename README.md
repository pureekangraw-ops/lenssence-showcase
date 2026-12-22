# Lenssence Showcase

**Give AI access to the browser. Keep security in your hands.**

What happens to your browser data when an AI client connects? How can you revoke access? What prevents consequential actions from running without confirmation?

Explore the actual security code and test evidence below for Lenssence, a local-first Chrome browser inspection and MCP bridge. If Lenssence fits your needs, purchase the Developer Kit and build your own AI-powered browser tools without starting from scratch.

**[Buy Lenssence Developer Kit v1.3.0 on Polar — $49 one-time](https://buy.polar.sh/polar_cl_KPrtj0SpM76NYWjr7mbVDe6T3YoNk6y388qef2yjoLZ)** · **[Buy on itch.io](https://yggmetro.itch.io/lenssence-developer-kit)**

[YGG METRO](https://yggmetro.com) · [Support](https://yggmetro.com/support) · [Privacy](https://yggmetro.com/privacy)

## Lenssence Developer Kit v1.3.0 in Chrome

The kit includes the Chrome extension source, the optional local MCP server, an interactive Test Arena and installation guides. Use desktop Chrome in Developer mode. The server and Arena require Node.js 20 or later.

### Edit text in English and Thai

The orange outline marks the rich text editor on Quill. The example shows both languages in one field.

![Quill editor with English and Thai text and the Lenssence side panel](assets/v1.3.0/01-quill.png)

### Find a link in a large table

Lenssence highlights one link in a Wikipedia table. The side panel reports 4,658 blocks for this scan. Counts and timings vary by page and device.

![Highlighted link in a Wikipedia table](assets/v1.3.0/02-wikipedia.png)

### Check form fields before submitting

The Selenium demo shows filled fields alongside a highlighted disabled input and a read-only input.

![Selenium test form with a disabled input highlighted](assets/v1.3.0/03-web-form.png)

**DevKit v1.3.0 ZIP SHA-256**  
`24b6582e410ce561aa4572e10ec2add77c9ec78d119bd2dd6a11318e807b9624`

## Live browser performance snapshots

Measured on **21 December 2026, at approximately 08:35 ICT (UTC+7)** using Lenssence Lab in Chrome, with **AI View (Clean)** and **ALL (Full Structure)** selected. These are point-in-time observations of real websites, not synthetic benchmarks.

| Website | DOM nodes | Generated blocks | Scan time | Filtered payload | Payload reduction |
| --- | ---: | ---: | ---: | ---: | ---: |
| [CoinMarketCap](https://coinmarketcap.com/) | 4,833 | 1,386 | 627 ms | 193.01 KB | 86.3% |
| [GitHub — VS Code Issues](https://github.com/microsoft/vscode/issues) | 1,877 | 518 | 224.9 ms | 85.85 KB | 84.0% |
| [Wikipedia — GDP (nominal)](https://en.wikipedia.org/wiki/List_of_countries_by_GDP_(nominal)) | 5,648 | 2,889 | 459.9 ms | 608.00 KB | 80.3% |

The reduction is the **payload-size reduction reported by Lenssence at capture time**. It is not a measured reduction in model tokens, inference cost or end-to-end task latency. Scan time describes the scan itself, not total page load or AI execution time. Results vary with page state, hardware, filter settings and browser conditions.

### CoinMarketCap — dynamic market data

![CoinMarketCap inspected by Lenssence Lab, showing 4,833 DOM nodes, 1,386 blocks, 627 ms scan time and 86.3% payload reduction](assets/performance/coinmarketcap.png)

### GitHub — dense issue navigation and controls

![VS Code Issues inspected by Lenssence Lab, showing 1,877 DOM nodes, 518 blocks, 224.9 ms scan time and 84.0% payload reduction](assets/performance/github-vscode-issues.png)

### Wikipedia — large structured document

![Wikipedia GDP page inspected by Lenssence Lab, showing 5,648 DOM nodes, 2,889 blocks, 459.9 ms scan time and 80.3% payload reduction](assets/performance/wikipedia-gdp.png)

The screenshots retain the actual developer overlay and measurement panel. Browser chrome and the connection credential field were removed for privacy; measurement values and website evidence were not altered. These are vendor-captured single-run snapshots, not an independently reproduced benchmark or a comparison with another browser automation product.

## Security in practice (v1.2.0 source excerpts)

Explore examples of the **security code inside Lenssence Developer Kit 1.2.0**, with corresponding test evidence showing how these safeguards work in the product.

### Browse security examples

- [Pairing and token storage](security-examples/01-pairing-token.md)
- [Origin restrictions](security-examples/02-origin-restrictions.md)
- [Unpair and token revocation](security-examples/03-unpair-revocation.md)
- [Command and destructive action guards](security-examples/04-command-and-action-guards.md)
- [Security test evidence](security-examples/05-tests.md)

### 1. Pairing must create a revocable credential

A successful one-time-code pairing generates a random 192-bit token; the persisted pairing record contains its SHA-256 hash. The active-token lookup rejects revoked credentials.

Source: `packages/mcp-server/src/pairing.mjs`, lines 136–154 in the DevKit 1.2.0 archive.

```js
    fails = 0;
    const token = crypto.randomBytes(24).toString('base64url');
    const id = crypto.randomUUID();
    const data = load();
    data.pairings.push({ id, tokenHash: sha256(token), extensionId: extId, createdAt: new Date(t).toISOString(), revokedAt: null });
    save(data);
    rotateCode(); // single use
    return { ok: true, status: 200, token, pairingId: id, extensionId: extId };
  }

  /** Returns the active pairing for a token, or null if unknown or revoked. */
  function verifyToken(token) {
    if (!token) return null;
    const h = sha256(token);
    for (const p of load().pairings) {
      if (safeEq(p.tokenHash, h)) return p.revokedAt ? null : p;
    }
    return null;
  }
```

### 2. Pairing origin restrictions

Browser web origins are rejected by the pairing origin policy. Once a pairing exists, its extension identity is bound to that pairing. The origin check alone is not authentication; non-browser clients still require credentials. The Chrome Web Store extension ID was not pinned in this archive.

Source: `packages/mcp-server/src/pairing.mjs`, lines 107–115 in the DevKit 1.2.0 archive.

```js
  /** Origin policy used for both /pair and the WebSocket upgrade. */
  function originAllowed(origin, pairedExtensionId = null) {
    if (origin == null || origin === '') return true; // non-browser client; token still required
    const id = parseExtensionOrigin(origin);
    if (!id) return false; // web pages / other schemes can never talk to the bridge
    if (pairedExtensionId) return id === pairedExtensionId;
    if (allow.size) return allow.has(id);
    return true; // no pinned ID yet: the one-time code is the proof; the ID is then bound to the pairing
  }
```

### 3. Unpair reports what actually happened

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

### 4. Packaged commands and destructive action confirmation

The bridge rejects commands outside its packaged allowlist. Actions classified as destructive require an explicit confirmation flag before execution. This is a guardrail, not a guarantee that classification can detect every risky action.

Source: `packages/extension/src/background/service-worker.js`, lines 368–374 in the DevKit 1.2.0 archive.

```js
    if (msg.method === 'tab.command') {
      const { tabId, command } = msg.params || {};
      const cmdType = command && typeof command === 'object' ? command.type : null;
      if (!ALLOWED_BRIDGE_COMMANDS.has(cmdType)) {
        reply(false, `Command not permitted: ${String(cmdType).slice(0, 60)}`);
        return;
      }
```
Source: `packages/extension/src/content/executor.js`, lines 167–186 in the DevKit 1.2.0 archive.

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

### 5. Reviewable tests

The following are excerpts of the original unit tests, with synthetic values. They are not a standalone runnable suite; the full test harness ships with the commercial DevKit.

Source: `tests/unit/pairing.test.mjs`, lines 73–90 in the DevKit 1.2.0 archive.

```js
test('revoke: token stops working, survives restart, new pairing gets new token, others unaffected', () => {
  const dir = tmpDir();
  const pm = createPairingManager({ configDir: dir });
  const a = pm.pair(pm.currentCode().code, EXT_A);
  const b = pm.pair(pm.currentCode().code, EXT_B);
  assert.ok(pm.verifyToken(a.token));
  assert.ok(pm.verifyToken(b.token));
  pm.revoke(a.pairingId);
  assert.equal(pm.verifyToken(a.token), null);
  assert.ok(pm.verifyToken(b.token), 'other pairing unaffected');
  const restarted = createPairingManager({ configDir: dir });
  assert.equal(restarted.verifyToken(a.token), null, 'revoked token stays revoked after restart');
  const a2 = restarted.pair(restarted.currentCode().code, EXT_A);
  assert.notEqual(a2.token, a.token);
  assert.ok(restarted.verifyToken(a2.token));
  const raw = fs.readFileSync(path.join(dir, 'pairings.json'), 'utf8');
  assert.ok(!raw.includes(a.token), 'raw token is never stored');
});
```
Source: `tests/unit/privacy.test.mjs`, lines 24–40 in the DevKit 1.2.0 archive.

```js
test('password / OTP / token-named inputs are classified sensitive', () => {
  assert.equal(types.isSensitiveField(fakeInput({ type: 'password' })), true);
  assert.equal(types.isSensitiveField(fakeInput({ type: 'text', autocomplete: 'one-time-code' })), true);
  assert.equal(types.isSensitiveField(fakeInput({ type: 'text', name: 'api_key' })), true);
  assert.equal(types.isSensitiveField(fakeInput({ type: 'text', name: 'city' })), false);
});

test('URLs have sensitive query and hash parameters scrubbed', () => {
  const out = types.sanitizeUrlSecrets('https://example.test/cb?token=FAKE123&q=shoes#access_token=FAKE456');
  assert.ok(!out.includes('FAKE123') && !out.includes('FAKE456'), out);
  assert.ok(out.includes('q=shoes'));
});

test('inline secrets in text are redacted', () => {
  const out = types.redactInlineSecrets('Authorization: Bearer abcdefghijklmnopqrstuvwxyz0123456789 end');
  assert.ok(!out.includes('abcdefghijklmnopqrstuvwxyz0123456789'), out);
});
```

## Verification of the v1.2.0 archive

On 2026-12-21, the original DevKit 1.2.0 archive was retrieved from the release storage and its SHA-256 matched the accompanying checksum manifest.

```text
278c6a4085f2ad5916b7b052b1bf971a472853a21b9a98984b5c90061fea79bb  lenssence-pro-devkit-v1.2.0.zip
```

The targeted tests were executed from the extracted archive using:

```sh
node --test tests/unit/pairing.test.mjs tests/unit/privacy.test.mjs
```

**Result: 13 passed, 0 failed.** Coverage included code rotation, rejected origins, token revocation across restart, legacy credential revocation, live WebSocket closure, known sensitive field/URL/text redaction, manifest checks and checks for remote-code primitives.

This is a focused vendor verification, not an external security audit or proof of every possible threat. We did not rerun the full regression suite for this showcase.

## Security boundaries and limitations

- Standalone mode does not require an AI connection; when you connect an AI client, requested page data may be transmitted to that client and subject to its own privacy practices.
- Sensitive-field and text masking is heuristic; it cannot reliably recognize every secret, including information rendered in images or canvas.
- A compromised device or local OS account is outside this protection boundary.
- Unpairing while the server is unavailable clears the local token but may require server-side revocation.
- The confirmation flag is an application-level requirement; it does not replace your own review of consequential actions.

## About this repository

The excerpts are provided for transparency and evaluation only. Copyright YGG METRO. No source-code redistribution or commercial license is granted by this showcase. The commercial Developer Kit is available through the purchase links above.

Report suspected security issues privately to **admin@yggmetro.com**; do not include secrets or private page data in public issues.

