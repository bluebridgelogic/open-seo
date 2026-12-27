# Blue Bridge Open SEO setup

Deployed 2026-09-17 as a private SEO research tool. No paid SEO queries have been run during setup.

## Deployment

- App: https://open-seo-selfhost.jameshollister.workers.dev
- Local checkout: BlueBridge/marketing/open-seo
- Fork (origin): https://github.com/bluebridgelogic/open-seo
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

Google Search Console is configured (GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, BETTER_AUTH_SECRET in .env.selfhost). Every deploy replaces the Worker's variables and secrets with the env file, so never set them only in the Cloudflare dashboard. BETTER_AUTH_SECRET encrypts the saved Google tokens: keep it unchanged, or Google must be reconnected (it was replaced on 2026-12-27). The OpenRouter-backed assistant is optional and unconfigured. The MCP endpoint is deployed, but managed OAuth/client integration has not been configured.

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
export ALCHEMY_PROFILE=bluebridge-open-seo
export CLOUDFLARE_ACCOUNT_ID=ffd77fe3286256b0752ef9ab3b562902
git fetch upstream && git merge upstream/main
corepack pnpm install --frozen-lockfile
node scripts/selfhost-deploy-preflight.mjs
corepack pnpm build:report-widgets
corepack pnpm exec vite build --mode selfhost
corepack pnpm exec tsc --noEmit
corepack pnpm test
corepack pnpm exec wrangler d1 export open-seo-db-selfhost --remote --output ~/backups/open-seo/<date>.sql
corepack pnpm alchemy deploy deploy/alchemy/alchemy.run.ts --env-file .env.selfhost --stage selfhost --profile bluebridge-open-seo --dry-run
corepack pnpm alchemy deploy deploy/alchemy/alchemy.run.ts --env-file .env.selfhost --stage selfhost --profile bluebridge-open-seo --yes
```

If Alchemy reports "Cloudflare OAuth refresh failed", run `corepack pnpm alchemy login deploy/alchemy/alchemy.run.ts --profile bluebridge-open-seo --configure` in an interactive terminal. Choose OAuth, customize scopes, and add `access:write` to the defaults.

Updated 2026-12-27 to upstream v0.1.38 (48 D1 migrations, 96 total).

Always set ALCHEMY_PROFILE in the environment as well as the CLI profile flag. Bootstrap attempted to use the default profile without that environment variable with this Alchemy version. The state store is already bootstrapped; do not recreate it.

See docs/SELF_HOSTING_CLOUDFLARE.md and docs/SELF_HOSTING_CLOUDFLARE_OPERATIONS.md for upstream maintenance and optional MCP configuration. Alchemy manages the app's Access policy, so edit ACCESS_ALLOWED_EMAILS in .env.selfhost and redeploy for access changes.
