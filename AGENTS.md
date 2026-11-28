> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- "Organization" = company/agency account (holds billing). "Business" = one tracked brand. Don't say "workspace" or "account" for these.
- "Contact" for an identified person; the dashboard page is **Leads**.
- "Tracking script" (the UI also says "Tracking Pixel"); "custom tracking domain" for the CNAME subdomain.
- "Captured Email" = typed but not submitted; "lead" = opt-in.
- Annie = the in-app AI assistant.

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Customer-facing only. No internal services, infra, admin app or super-admin impersonation.
- Only document behaviour the code actually implements, not catalog marketing copy.
- The tracking script has no browser JS API; send events via integrations or the REST API.
- Don't document: tracking-service ingest endpoints (`/api/v1/s|c|e`), `GET /integration/meta/token`, the extension's AI chat, off-by-default `meta_*` MCP tools, Shopify cart-attribute allow-list.
- `developers/api/openapi.json` is a cleaned copy of `https://api.roaspy.com/documentation/public.json` (API-key auth only, 3.1 nullables converted to 3.0, `if/then/else` removed). Re-apply those edits when refreshing it.
