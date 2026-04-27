# Affiliates

Operates **affiliate** sites for Castalia: Cloudflare **Worker** (password before GitHub Pages), **Supabase** org/membership data, and **DNS** helpers for `*.affiliates.castalia.institute`.

| Path | Role |
|------|------|
| `affiliates-edge/` | Wrangler project: edge auth, KV, deploy |
| `supabase/migrations/` | `affiliate_organizations`, memberships, Aurnova seed |
| `scripts/add-affiliate-cname-cloudflare.sh` | CNAME to `*.github.io` |

## Quick start

- Edge: `cd affiliates-edge && npm install` — set KV id in `wrangler.toml`, `npx wrangler secret put SESSION_HMAC_KEY`, `npm run set-password -- <slug> '…'`, `npm run deploy`, then add Worker routes on the `affiliates` zone.
- DB: `supabase db push` (or run SQL in the project SQL editor) against your Supabase project.
- CNAME: run `add-affiliate-cname-cloudflare.sh` with a **DNS:Edit** API token; see script header.
