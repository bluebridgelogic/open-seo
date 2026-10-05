# Blue Bridge Open SEO setup

Deployed 2026-09-17 as a private SEO research tool. No paid SEO queries have been run during setup.

## Deployment

- App: https://open-seo-selfhost.jameshollister.workers.dev
- Local checkout: BlueBridge/marketing/open-seo
- Fork (origin): https://github.com/jamesBlueBridge/open-seo
- Upstream: https://github.com/every-app/open-seo
- Cloudflare account: ffd77fe3286256b0752ef9ab3b562902
- Alchemy profile: bluebridge-open-seo; stage: selfhost.
- App Worker: open-seo-selfhost. Background Worker: open-seo-selfhost-audit (public URL and preview URLs disabled).
- Resources: open-seo-db-selfhost, open-seo-r2-selfhost, open-seo-kv-selfhost, open-seo-oauth-kv-selfhost, site-audit-workflow-selfhost, rank-check-workflow-selfhost.
- Alchemy deployment state: alchemy-state-store Worker on the same account.
- Access application: 5f06ce01-69d4-43a3-ae94-d9adae083089. Reusable policy: 19b288ce-6ac3-4b9d-a6b1-6a0d00702e34.
- Access allows only james@bluebridgelogic.com, through the existing jhollister.cloudflareaccess.com team with email one-time PIN login.
- Telemetry is disabled.

## Credentials

.env.selfhost is ignored by Git and restricted to mode 0600. The DataForSEO Base64 credential is configured as a secret binding in Cloudflare. Its structure was checked without displaying it; no provider request was made to validate the account balance or data access. Never commit this file or paste its contents into logs.

Google Search Console and the OpenRouter-backed assistant are optional and unconfigured. The MCP endpoint is deployed, but managed OAuth/client integration has not been configured.

## Verification

- Self-host production build and TypeScript checks passed.
- 27 existing self-host configuration/authentication error tests passed.
- Deployment completed successfully.
- D1 read query confirmed 48 applied migrations.
- Anonymous requests to /, /api/health, and /mcp redirect to Cloudflare Access.
- Access application references the reusable email allowlist policy.
- Runtime bindings confirm cloudflare_access authentication, disabled telemetry, and DataForSEO secret storage.
- Background Worker has no public workers.dev or preview URL.

Remaining user check: sign in as james@bluebridgelogic.com, confirm the dashboard opens, and visit /api/health after login. An authenticated application session has not been tested by the agent.

## Updates

Use the pinned package manager through Corepack. This machine does not currently expose pnpm directly on PATH, so the upstream deploy:selfhost script builds successfully but stops when its nested pnpm command runs. The equivalent explicit sequence used here is:

```sh
corepack pnpm install --frozen-lockfile
ALCHEMY_PROFILE=bluebridge-open-seo node scripts/selfhost-deploy-preflight.mjs
corepack pnpm exec vite build --mode selfhost
corepack pnpm exec tsc --noEmit
ALCHEMY_PROFILE=bluebridge-open-seo corepack pnpm alchemy deploy --env-file .env.selfhost --stage selfhost --profile bluebridge-open-seo --dry-run
ALCHEMY_PROFILE=bluebridge-open-seo corepack pnpm alchemy deploy --env-file .env.selfhost --stage selfhost --profile bluebridge-open-seo --yes
```

Always set ALCHEMY_PROFILE in the environment as well as the CLI profile flag. Bootstrap attempted to use the default profile without that environment variable with this Alchemy version. The state store is already bootstrapped; do not recreate it.

See docs/SELF_HOSTING_CLOUDFLARE.md and docs/SELF_HOSTING_CLOUDFLARE_OPERATIONS.md for upstream maintenance and optional MCP configuration. Alchemy manages the app's Access policy, so edit ACCESS_ALLOWED_EMAILS in .env.selfhost and redeploy for access changes.
