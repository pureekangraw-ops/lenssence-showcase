# Developer Kit verification history

## 1.3.1 · 2026-12-23 UTC

We built the reference ZIP twice and compared the bytes. Both builds matched. We extracted the ZIP and installed dependencies in a clean folder on Linux x64.

| Check | Observed result |
| --- | --- |
| Package verification | 12 of 12 checks passed |
| Unit tests from the ZIP | 75 of 75 passed on Node.js 24.22.3 |
| Playwright Chromium | 11 of 11 Test Arena missions passed, along with the MCP bridge and regression suites |
| Screenshot targeting | An active tab returned an image. A background request with activation disabled returned no image. |
| Memory | The test client recalled a saved target after reloading the page. |
| Independent server check | The server listed 13 MCP tools and rejected an unauthenticated request with HTTP 401. |

These results cover the reference ZIP and the listed environment. Desktop Chrome on other operating systems and files downloaded through individual buyer accounts need separate verification.

**Reference SHA-256** `f2ae12a36b20197431130e4f7c6289e082efc6c293560575582daf342c5396ec`

## 1.3.0 · 2026-12-22 UTC

We checked the original archive and ran 13 targeted pairing and privacy tests. All 13 passed. The 1.3.1 run covered a broader suite, so the counts measure different scopes.

**Historical SHA-256** `24b6582e410ce561aa4572e10ec2add77c9ec78d119bd2dd6a11318e807b9624`

[Back to the kit](../README.md)
