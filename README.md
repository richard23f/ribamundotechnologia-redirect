# Redirect: ribamundotechnologia.es → www.ribamundotecnologia.es

Permanent redirect (**301**) from the alternate domain to the canonical site:

| From | To |
|------|-----|
| `http://ribamundotechnologia.es/*` | `https://www.ribamundotecnologia.es/*` |
| `https://ribamundotechnologia.es/*` | `https://www.ribamundotecnologia.es/*` |
| `http://www.ribamundotechnologia.es/*` | `https://www.ribamundotecnologia.es/*` |
| `https://www.ribamundotechnologia.es/*` | `https://www.ribamundotecnologia.es/*` |

Paths and query strings are preserved where the host supports it.

## DNS

Point **`ribamundotechnologia.es`** (and optionally **`www.ribamundotechnologia.es`**) at this redirect deployment. Do **not** point them at the main corporate hosting.

## Deploy

- **Vercel** — deploy this folder; add `ribamundotechnologia.es` (and `www` if used) as custom domains.
- **Netlify** — deploy; add the same custom domains (`netlify.toml`).
- **Cloudflare Pages** — publish with `_redirects` in the output directory.
- **IIS** — site root with `web.config`; bindings for `ribamundotechnologia.es`.
- **Apache** — `.htaccess` in that vhost’s document root.