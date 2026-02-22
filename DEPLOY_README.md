# Deploying Cyber Nexus

## GitHub Pages Deployment

To enable GitHub Pages for this repository and publish the site, please follow these steps:

1. Go to your repository on GitHub.
2. Navigate to **Settings** > **Pages** (under the "Code and automation" section).
3. Under **Build and deployment**, set the **Source** to `Deploy from a branch`.
4. Under **Branch**, select the `main` branch and `/ (root)` folder, then click **Save**.
5. Wait a few minutes for the GitHub Actions deployment to complete.

## Custom Domain Configuration (DNS)

The repository now contains a `CNAME` file pointing to `cybernexus.me`. You need to configure your domain's DNS settings:

1. Go to your DNS provider (e.g., Cloudflare, Namecheap).
2. Create **A Records** pointing your root domain (`@` or `cybernexus.me`) to the following GitHub Pages IP addresses:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. If you want to use the `www` subdomain, create a **CNAME Record** for `www` pointing to `beyondthebozo.github.io.`.

> **Note on Cloudflare:** If you are using Cloudflare, ensure you are NOT pointing a Cloudflare Tunnel at the root domain while using GitHub Pages. The DNS records should resolve directly to GitHub Pages IPs. You can keep the proxy status on (orange cloud), but use standard A records, not a tunnel for the root.

## Testing Checklist

Once the DNS propagates and GitHub Pages finishes publishing, verify the following:

- [ ] View the page at `https://cybernexus.me` and ensure there are no SSL certificate errors.
- [ ] Check mobile responsiveness by shrinking your browser window or viewing on a phone.
- [ ] Hover over all Call to Action (CTA) buttons to ensure hover states work.
- [ ] Click a Team member card to ensure the modal opens properly and includes social links.
