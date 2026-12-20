# Summit Handyman Services LLC website

Responsive static one-page website.

- `index.html`: content, SEO metadata and business structured data
- `styles.css`: responsive styling
- `script.js`: estimate request email handoff

## Deploy with Cloudflare Pages
Connect this repository to Cloudflare Pages, select the `main` branch, leave the build command empty, and set the build output directory to `/` (repository root). Deploy as a static site. Each commit to `main` triggers a new deployment.

## Before launch
- The estimate form opens the visitor's email app; it does not store or automatically transmit leads. A form backend is needed for direct submissions.
- No fabricated customer reviews are displayed. Add only genuine reviews with permission.
- Confirm services and licensing/permit limits before publishing.
- Connect the custom domain after the first successful deployment. Follow Cloudflare's exact DNS instructions and preserve existing email MX/TXT records at Namecheap.
