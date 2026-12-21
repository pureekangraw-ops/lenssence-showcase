# 2. Pairing origin restrictions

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

[Back to Showcase](../README.md)
