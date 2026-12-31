# The Refinery for Cursor

A second set of design eyes in your development workflow. The Refinery brings a design review framework shaped by 20+ years of product design experience to the websites you build with AI.

The plugin connects Cursor to [The Refinery on Apify](https://apify.com/atlasmakes/website-design-audit). No separate AI provider key or local analysis engine is needed.

## What it does

- Reviews a public website page on desktop and mobile using the Refinery service.
- Surfaces visual hierarchy, clarity, consistency, responsive design and usability findings.
- Turns a structured review into prioritized implementation suggestions.
- Helps compare an earlier report against a later one in the conversation.
- Optionally requests the captured screenshot evidence in Apify run storage.

## Install independently

This connector is prepared for independent distribution, not an official Cursor Marketplace listing. Choose one setup; do not enable duplicate MCP connections.

### Option A: local plugin (includes the design-review skill)

1. Download this repository as a ZIP (Code → Download ZIP) or clone it.
2. Rename the extracted repository folder to `the-refinery`, then copy it to `~/.cursor/plugins/local/the-refinery` on macOS/Linux, or `%USERPROFILE%\.cursor\plugins\local\the-refinery` on Windows. Verify that `.cursor-plugin/plugin.json` is at the root of that folder.
3. Restart Cursor or reload its window. Look for The Refinery under installed/local plugins, enable its MCP connection and authenticate with your own Apify account. Your organization may restrict local plugins.
4. Keep write-tool approval enabled. Run the metadata-only test below before an actual review.

### Option B: direct MCP connection (no plugin skill required)

**Manual setup — verified in Cursor**

1. If you installed the local plugin first, disable its MCP connection temporarily. Do not uninstall it or sign out.
2. Open Cursor’s global MCP configuration (`~/.cursor/mcp.json` on macOS/Linux; `%USERPROFILE%\.cursor\mcp.json` on Windows). If you cannot find the settings, ask Cursor to merge the configuration below into that file, preserving existing entries and credentials.
3. Add the following server to `mcpServers`. If the file already has servers, merge this entry into the existing object instead of replacing the file.

```json
{
  "mcpServers": {
    "refinery-apify-direct": {
      "url": "https://mcp.apify.com/?tools=fetch-actor-details,call-actor,get-actor-run,get-key-value-store-record,get-dataset-items"
    }
  }
}
```

4. Save, restart Cursor, find **Refinery Apify Direct** under MCPs, and sign into your own Apify account. Review the OAuth consent screen; it may request full account API access. Keep write-tool approvals enabled.
5. Start a new chat and run the metadata-only test below. No run or purchase is required. The manual setup was verified December 31, 2026; it retrieved the Actor input schema, $1 pricing and cost-cap tool schema.

Optional: [Open Cursor’s one-click installation link](https://cursor.com/install-mcp?name=refinery-apify&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9ZmV0Y2gtYWN0b3ItZGV0YWlscyxjYWxsLWFjdG9yLGdldC1hY3Rvci1ydW4sZ2V0LWtleS12YWx1ZS1zdG9yZS1yZWNvcmQsZ2V0LWRhdGFzZXQtaXRlbXMifQ%3D%3D). If it closes without adding a connection, use the verified manual setup. Do not enable duplicate connections. The direct option installs tools only, not the local plugin skill.

**Metadata-only test:**

> Using only the refinery-apify-direct MCP connection (or the one-click connection, if installed), fetch details for exactly atlasmakes/website-design-audit. Confirm the current public URL input schema, pricing, account eligibility if available, and that call-actor supports callOptions.maxTotalChargeUsd. Do not run anything, buy credits, change files or spend money.

**Review prompt:**

> Use only atlasmakes/website-design-audit. Review [public URL] in this context: [nonconfidential product context]. Check the live input schema and price first. Explain whether my Apify account is eligible for a full review versus an illustrative sample. Ask me to approve one run and its exact URL, context, screenshots and maximum charge of $1. Only use call-actor with callOptions.maxTotalChargeUsd: 1; stop if the cap cannot be confirmed. Do not retry automatically. Retrieve the same run's OUTPUT and distinguish sample reports from actual findings. Preserve intentional design, prioritize verifiable fixes and do not edit or deploy the project without my permission.

Full reviews use your own eligible Apify billing. Prepaid eligibility and customer onboarding details are awaiting Apify clarification; this connector does not purchase credits, manage payment credentials, or switch payment paths. If you only have a Free account, expect a sample.

## Use it

Connect the plugin's Apify MCP server using your own Apify account (OAuth). Then ask:

> Use The Refinery to review my public preview URL before launch. Focus on visual hierarchy and mobile usability. Show me the cost and ask before running.

For direct availability testing without a review:

> Find The Refinery's exact Actor, show its current input schema and price, and do not run anything.

The service accepts one public page per review. Localhost, private networks, authentication-only pages, query strings and fragments are not supported. Use nonsensitive product context only.

## Pricing

Installation and the plugin itself are free. A full completed review is currently $1 for eligible paid Apify customers. Free-plan customers receive an illustrative sample report, not an analysis of their URL; no completed-review event is billed for the sample. Availability is subject to capacity and the customer's run budget. The skill instructs the agent to ask for approval before each review and to request a $1 per-run Apify event charge cap. The cap is not a cap on unrelated account activity or other platform usage. Do not enable automatic write approval. Apify handles the account and payment; no separate AI key is required.

The plugin does not automatically run on a file save, commit or deploy. Failed or unclear billing/delivery results should not be retried automatically.

## Privacy and permissions

The plugin connects to Apify using a hosted MCP server. The MCP configuration requests a small tool set for lookup, execution and output retrieval. Apify may expose additional related tools. OAuth consent may request full Apify API access; this is not restricted to The Refinery. Before authorizing, inspect the server and consent screen. In Cursor, keep write-tool approvals enabled rather than allowing all writes automatically. The underlying MCP call and storage tools can access other resources authorized by your Apify account; the Refinery skill instructs the agent to use only the named Actor and the storage from its own run. These skill instructions are not a technical access-control boundary.

Only share a URL and context you have permission to submit. The plugin contains no provider credentials, private analysis source, or local execution hooks. Reports are AI-generated advice and should be verified before implementation; they are not an accessibility certification or conversion guarantee.

[The Refinery](https://therefinery.design) · [Atlas](https://www.anatlasproject.com)

## Support and access removal

Report issues through the [Actor Issues tab](https://apify.com/atlasmakes/website-design-audit/issues). Disable the MCP connection in Cursor and revoke its authorization in Apify account settings if you stop using the integration. Never submit API tokens, private source code, confidential context or authenticated URLs.
