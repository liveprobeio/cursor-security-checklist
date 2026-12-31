# Cursor Security Checklist

A pre-deploy security checklist for apps built with Cursor (or any AI coding assistant), maintained by [LiveProbe](https://liveprobe.io). Cursor optimises for a working result; this list covers the adversarial review that has to happen before that result meets the public internet.

Full guide with reasoning for each item: [Cursor Security Checklist & Safe Deployment Guide](https://liveprobe.io/guides/cursor-security-checklist)

## Secrets

- [ ] Grep the repo **and the built bundle** for API keys, tokens and connection strings
- [ ] No service-role or admin keys behind public env prefixes (`NEXT_PUBLIC_`, `VITE_`, etc.)
- [ ] `.env` files are gitignored in practice, not just in intention
- [ ] Anything ever committed has been rotated (deleting it later does not unpublish it)

## Data access

- [ ] Row-level security / Firestore rules deny by default and allow explicitly
- [ ] Tested as a second, unprivileged user: cannot read or write another user's records
- [ ] Storage buckets are private unless the contents are meant to be public

## Routes and auth

- [ ] Every API route checks authentication — not just the pages that call it
- [ ] Every route checks authorisation for the specific record requested (IDOR)
- [ ] Webhook handlers verify signatures and distrust payload contents
- [ ] Rate limiting on auth, password-reset and other abuse-prone endpoints

## Headers and exposure

- [ ] Content-Security-Policy, HSTS, `X-Content-Type-Options: nosniff` and frame protection present **on the deployed site**
- [ ] `/.env`, `/.git` and debug endpoints return 404 in production
- [ ] CORS allows named origins, not `*` with credentials
- [ ] TLS certificate valid, with renewal automated

## Dependencies and editor config

- [ ] `npm audit` (or equivalent) clean, unused packages removed, versions pinned
- [ ] New packages the agent suggested have been eyeballed for typosquatting
- [ ] `.cursor/mcp.json` and rules files reviewed in PRs like executable config
- [ ] MCP servers get least-privilege filesystem/network access

## After launch

- [ ] Uptime, TLS expiry and security headers monitored continuously — config drifts
- [ ] Error tracking and logs reviewed for auth failures and probing
- [ ] A second pair of eyes on the next AI-generated feature, same as this one

## Why this exists

The failures we see in AI-built production apps are rarely exotic. They are permissive defaults that survived because everything worked. [LiveProbe](https://liveprobe.io) continuously verifies the live site — uptime, TLS, headers and exposure — so a dropped header or an expiring certificate is caught by monitoring, not by an attacker.

## Contributing

Spotted a check that belongs here, or one that is overkill? Open an issue or a pull request — real-world war stories especially welcome.
