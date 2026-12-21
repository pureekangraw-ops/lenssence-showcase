# 1. Pairing must create a revocable credential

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

[Back to Showcase](../README.md)
