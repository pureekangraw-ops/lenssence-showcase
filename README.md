# Lenssence Developer Kit v1.3.3

**Scan, navigation and editor-input reliability update** · Desktop Chrome · Local MCP server · **US$19 one-time purchase**

Build a browser assistant or a QA workflow that can show you the exact link it found before you click. Start with the Chrome extension, then pair the included local server to use your own MCP client.

**[Buy on Polar](https://buy.polar.sh/polar_cl_KPrtj0SpM76NYWjr7mbVDe6T3YoNk6y388qef2yjoLZ)** · **[Buy on itch.io](https://yggmetro.itch.io/lenssence-developer-kit)** · [Update an existing installation](#updating-an-existing-installation)

## What's new in 1.3.3

| QA task | What you can check in 1.3.3 |
| --- | --- |
| Inspect a checkout form | Focus on the form and keep the full-page results available for the next step. |
| Verify a field after typing | See if the field lost the value you entered, so you can stop before submitting. |
| Check a page after it changes | Run a manual scan when the new content is visible. |
| Follow a link or change pages | Improved destination verification after navigation. If an action's result is uncertain, inspect the current page before retrying to avoid duplicate actions. |
| Inspect a supported terminal or code editor | Improved input handling for supported terminal and code-editor widgets. Test the interaction in your own environment before relying on it. |

**Try it on a test form.** Scan the page, inspect the form, and enter a sample quantity such as `3`. Check whether the field kept the value. If the page updates the order summary, scan again and compare the quantity with the summary before submitting.

The v1.3.3 Developer Kit is available for US$19 through the storefront links above (US$19 minimum on itch.io). No discount code is needed; earlier launch offers have ended. Verify the download against the SHA-256 reference below.

## Release history

| Date (UTC) | Milestone | What changed for developers |
| --- | --- | --- |
| 2026-12-22 | **1.3.0** · [Archive verification](security-examples/05-tests.md) | The original kit demonstrated bilingual editing, link highlighting and form inspection. We verified 13 targeted checks against its ZIP. |
| 2026-12-23 | **1.3.1** · Security & Stability Update | Screenshot requests check the target tab. Toggle actions have tighter controls. The matching extension and server verify bridge commands. |
| 2026-12-24 | **1.3.1** · Storefront check | Both store listings showed the update at the original $49 price. Existing buyers can use their original purchase channel. |
| 2026-12-27 | **1.3.2** · Polar | Scoped scans and clearer feedback when filling forms. |
| 2026-12-31 | **1.3.3** · Developer Kit | Editor-input handling improvements, destination verification after navigation and a refreshed commercial package. |

**Why the tab check matters.** Suppose your QA client requests a screenshot of a test page while you're reading email in another tab. With tab activation disabled, Lenssence declines the request and returns no image. Switch back to the test page and try again.

[Original 1.3.0 launch on Product Hunt](https://www.producthunt.com/products/lenssence-developer-kit-1-3-0) · [Verification history](security-examples/05-tests.md)

## Find a link without clicking it

Open a page you have permission to inspect. In your MCP client, replace `42` with the tab ID from `lenssence_list_tabs`. This sample tool call highlights a matching link so you can review it.

```json
{
  "name": "lenssence_scan",
  "arguments": { "tabId": 42, "mode": "LINK", "highlightQuery": "Learn more", "highlight": true }
}
```

![Lenssence highlighting one link in a Wikipedia table in the 1.3.0 interface](assets/v1.3.0/02-wikipedia.png)

*The 1.3.0 interface showing a table lookup. The sample above uses a different link label.*

<details>
<summary>More 1.3.0 examples · bilingual editing and form inspection</summary>

![English and Thai text in a Quill editor with the Lenssence side panel](assets/v1.3.0/01-quill.png)

![A disabled field highlighted on a Selenium test form](assets/v1.3.0/03-web-form.png)

</details>

## What comes with the kit

- Editable Chrome extension and local MCP server source, an interactive Test Arena, automated tests and a Quickstart in the included README.
- A commercial developer license for personal, business and client projects. Keep the required notices. Redistribution or resale of the kit or lightly modified copies as a standalone source product is prohibited. See the included LICENSE.
- Local DevKit features without a separate activation key. Hosting, managed relays and third-party AI subscriptions are separate.

Use Developer mode in desktop Chrome. The server and Arena require Node.js 20+ and a terminal. Browser tests also require Playwright and browser binaries.

## Updating an existing installation

1. Open your Polar customer portal or original itch.io download page. If the new file is missing, contact [admin@yggmetro.com](mailto:admin@yggmetro.com) before paying again.
2. Verify the v1.3.3 Developer Kit ZIP against the reference below. Back up your edits, stop the old server and extract into a new folder.
3. Disable the older extension and load `packages/extension` from the new ZIP. Follow the Quickstart in the included `README.md` to start the matching server and pair it. Try the Test Arena before migrating your changes.

**v1.3.3 reference Developer Kit ZIP** · 220,532 bytes

**SHA-256**
`29a1ee85b4985664a2cb804774299c4368598c20d225e13fd629496c2530c834`

The reference checksum verifies package identity, not browser performance or buyer-side end-to-end acceptance.

The earlier v1.3.2 ZIP (256,635 bytes, 70 files; SHA-256 `f4c7ac2ca23a11962bb6659aefb1a3c5460a5a715d8802093583253d8c528faf`) passed 78 unit tests on Linux with Node.js 24. Browser end-to-end testing for that build was not verified. These results do not establish test coverage for v1.3.3. [Earlier test results](security-examples/05-tests.md).

## Working with browser data

Review visible text, URLs, forms and screenshots before sharing. Masking has limits. An AI client may forward data to its provider. Use trusted clients and inspect actions before approving them.

[Pairing](security-examples/01-pairing-token.md) · [Connection boundaries](security-examples/02-origin-restrictions.md) · [Unpairing](security-examples/03-unpair-revocation.md) · [Action checks](security-examples/04-command-and-action-guards.md)

This showcase is for evaluation. Purchasing the Developer Kit provides the full source and license. For support or private security reports, email [admin@yggmetro.com](mailto:admin@yggmetro.com) without credentials or private page content.

[Privacy](https://yggmetro.com/privacy#lenssence) · [Support](https://yggmetro.com/support) · [YGG METRO](https://yggmetro.com)
