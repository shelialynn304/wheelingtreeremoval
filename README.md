# Wheeling Tree Removal

Local lead-generation website for tree services in Wheeling, WV and the Ohio Valley.
Live at **https://wheelingtreeremoval.com** — hosted on GitHub, deployed via Cloudflare Pages.

## How the site makes money

Two tracks, both driven by the phone number on the site:

1. **Pay-per-call** — a Twilio tracking number on the site forwards to a local tree company;
   every qualified call is logged and billed. (See the pay-per-call tracker project.)
2. **AI receptionist** — a Vapi voice agent answers, qualifies the caller, and texts the lead
   to the business owner. Monthly retainer. (See the ai-receptionist project.)

## Site structure

| Page | Purpose |
|---|---|
| `index.html` | Homepage — services, trust signals, quote form |
| `tree-removal-wheeling-wv.html` | Main Wheeling service page |
| `tree-removal-warwood-wv.html`, `tree-removal-triadelphia-wv.html`, `tree-removal-moundsville-wv.html`, `tree-removal-mcmechen-wv.html`, `tree-removal-bethlehem-wv.html` | Neighborhood/city landing pages |
| `emergency-tree-removal-wheeling-wv.html` | Emergency/storm page — call-first CTAs |
| `stump-grinding-wheeling-wv.html` | Stump grinding service page |
| `tree-service-cost-calculator-wheeling-wv.html` + `js/tree-cost-calculator.js` | Interactive cost estimator |
| `how-much-does-tree-service-cost-in-wheeling-wv.html` | Cost guide article |
| `about-wheeling-tree-removal.html` | About / trust page |
| `thank-you.html` | Form confirmation landing page |
| `template-tree-page.html` + `TREE_PAGE_CITY_TEMPLATE.md` + `TREE_PAGE_CHECKLIST.md` | Template + checklist for new city pages |

Supporting files: `style.css`, `tracking.js` (gtag lead events: phone clicks, quote
button clicks, form submits), `sitemap.xml`, `CNAME`, `images/`.

## Phone number

The call-tracking number currently on the site is the owner's line. When the Twilio
tracking number is ready, swap it repo-wide with one command:

```bash
grep -rl '3045597566' --include='*.html' . | xargs sed -i 's/3045597566/<NEWNUMBER>/g'
grep -rl '304-559-7566' --include='*.html' . | xargs sed -i 's/304-559-7566/<NEW-DISPLAY>/g'
```

Then commit and push — Cloudflare Pages redeploys automatically.

## Quote forms

Forms post to **formsubmit.co** → `info@wheelingtreeremoval.com`, then redirect to
`thank-you.html` (via the `_next` hidden field). No backend needed. First submission
requires the one-time formsubmit activation email.

## Analytics

Google Analytics (gtag `G-1DSM0HZXWZ`) is loaded on content pages; `tracking.js`
fires `phone_click`, `quote_button_click`, and `quote_form_submit_attempt` events.

## Editorial standards

`EDITORIAL-STANDARDS.md` is the canonical content guide — every page needs a clear H1,
local context, honest claims, a working phone link, and a quote path. A GitHub Actions
workflow (`.github/workflows/editorial-audit.yml`) runs `scripts/editorial-audit.js`
on every push/PR to enforce the basics.

## Deploy

Push to `main` → Cloudflare Pages builds and deploys automatically. Custom domain
is set via the `CNAME` file (`wheelingtreeremoval.com`).
