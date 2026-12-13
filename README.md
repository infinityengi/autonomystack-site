# autonomystack.de

Static site for Cloudflare Pages.

## Files
- index.html: page content (edit the project cards and About text here)
- style.css: colors and layout

## Deploy steps
1. GitHub: create a public repo named `autonomystack-site` and upload index.html, style.css, and this README.
2. Cloudflare: sign up at cloudflare.com, then go to Workers & Pages > Create > Pages > Connect to Git and select the repo. Build command: leave empty. Build output directory: `/`. Save and deploy.
3. Test the `*.pages.dev` URL Cloudflare gives you.
4. Add the domain in Cloudflare: Add a site > enter autonomystack.de > choose the Free plan. Cloudflare shows two nameservers.
5. Porkbun: open the domain's settings and replace its nameservers with the two from Cloudflare. Propagation can take a few hours.
6. Cloudflare: in the Pages project, open Custom domains and add autonomystack.de (and www if you want it). Wait for HTTPS, then enable "Always Use HTTPS".

## Updating
Edit files, commit and push to GitHub. Cloudflare rebuilds and publishes automatically.
