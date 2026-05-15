# OAuth redirect bridge

Deploy this directory to any static host. Recommended: Cloudflare Pages (free), GitHub Pages, Vercel.

## Cloudflare Pages
1. Push this directory to a public repo.
2. In Cloudflare dashboard: Pages → Create project → Connect to Git → select the repo.
3. Build settings: leave empty (it's static). Output directory: `/`.
4. Once deployed, note the URL — for example `https://motka-export-oauth.pages.dev/`. Configure this URL in Webflow's OAuth application.

## Webflow OAuth app
1. In Webflow dashboard → Apps → Create app.
2. Redirect URI: paste deployed URL.
3. Scopes: `assets:read`, `assets:write`, `cms:read`, `cms:write`, `sites:read`, `sites:write`, `custom_code:read`, `custom_code:write`.
4. Copy `client_id` — used by the plugin. Store `client_secret` in a server-side token-exchange endpoint (next iteration); for Phase 2 we use PKCE so no server is needed.
