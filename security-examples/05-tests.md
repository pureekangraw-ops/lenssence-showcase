# 5. Reviewable tests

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

[Back to Showcase](../README.md)
