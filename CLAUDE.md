@AGENTS.md

# Public only

This site is public. Before adding anything, ask whether a customer could already see it in the app, the Chrome extensions, the public API or roaspy.com. If not, leave it out.

Never put these in the docs:
- internal service names, repo names, file paths, package names (`@roaspy-com/*`), env vars or config
- infrastructure and vendors behind the scenes (AWS, SQS, S3, Bedrock, Supabase, Clerk, PostHog, Sentry, Discord alerts, databases, queues)
- internal hosts, staging or dev URLs, admin app, super-admin or impersonation
- real keys, tokens, customer names, emails, business IDs or other customer data. Use obvious placeholders like `YOUR_API_KEY`
- internal limits, rate limits, retry logic or model settings, unless the UI or API shows them to the customer
- code-level detail such as ADRs, internal comments or how a feature is built. Describe what the customer sees and does
- features only on feature branches or `develop`. Exception: the user can approve one as **Coming soon**, with `tag: "Coming soon"` in the frontmatter and a `<Note>` at the top, as on `analytics/annie.mdx`

Read code from `origin/main`. Local checkouts are often on feature branches.

# Freshness check: "is my roaspy-docs up to date?"

roaspy-docs is derived from these sources. When asked whether the docs are up to date, check every one of them, not just git sync with GitHub.

## Sources of truth

1. **roaspy.com**: marketing site (features, pricing, plan names, integrations listed).
2. **help.roaspy.com**: existing help center articles.
3. **api.roaspy.com/docs** and `https://api.roaspy.com/documentation/public.json`: public REST API.
4. **Code repos in `/home/k3n5h31n/Work/Roaspy/`**: behaviour the product actually implements. Customer-facing ones:
   - `roaspy-platform`: dashboard UI, pages, settings, flows
   - `roaspy-api-service`: API endpoints, integrations, attribution logic
   - `roaspy-script`: tracking script behaviour, URL params, form tracking, cookies
   - `roaspy-tracking-service`, `roaspy-worker-service`: what gets tracked, conversions sent to Meta and Google
   - `roaspy-extension`: Chrome extensions
   - `roaspy-mcp`: MCP tools exposed to customers
   - `roaspy-shopify-app`, `roaspy-stripe-app`: integration setup
   - `roaspy-database`, `roaspy-shared`, `roaspy-ui`: supporting context only

   Skip internal-only repos: `roaspy-admin`, `roaspy-infrastructure`, `roaspy-mirror`, `roaspy-playground`, `clerk-data-migration`.

## How to check

1. `git fetch` roaspy-docs and confirm local `main` matches `origin/main` with a clean working tree.
2. For each code repo, `git fetch` and read `origin/main` (production), not the local checkout. Local branches may be on feature work. Never pull, stash or switch branches in those repos. Note anything on `origin/develop` that isn't on `main` yet as "upcoming".
3. Use `git log` since the docs' last commit date to find product changes that might affect docs. Map each relevant change to the doc page under `account/`, `analytics/`, `conversions/`, `developers/`, `extension/`, `getting-started/`, `integrations/` or `tracking/`.
4. Fetch `public.json` and diff it against `developers/api/openapi.json`. Account for the cleanups listed in AGENTS.md, so only real API changes show up.
5. Fetch roaspy.com and help.roaspy.com. Compare plan names, pricing, features and integrations with the docs. Where they disagree with the code, the code wins. Flag the conflict instead of copying marketing copy.
6. Scan the docs, including `developers/api/openapi.json`, for anything that breaks "Public only" above. Check whether each **Coming soon** page has shipped to `main`. If it has, drop the tag and note.
7. Report: what's in sync, what's outdated (with file and source), what's missing, and what's upcoming. Don't edit the docs unless asked.
