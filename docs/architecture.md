# Architecture

## Stack

| Component | Choice | Cost | Why |
|---|---|---|---|
| Static site generator | Hugo | Free | Fast builds, single binary, native Markdown+LaTeX, large ecosystem |
| Hosting | Cloudflare Pages | Free | Unlimited bandwidth, auto-deploy from GitHub, free SSL/DDoS protection |
| Domain registrar | Cloudflare Registrar | ~$10-15/yr | At-cost pricing, simplifies DNS since already on Cloudflare |
| LaTeX rendering | KaTeX | Free | Faster than MathJax, supports `$inline$` and `$$block$$` |
| Analytics | Cloudflare Web Analytics | Free | Privacy-friendly (no cookies), page views + top pages + visitors over time |
| CSS | Custom (no framework) | Free | Minimal site, no need for Tailwind/Bootstrap overhead |

## Design Decisions

### Blog format (Simon Willison-style)

The homepage shows post previews instead of just titles. This encourages both short and long posts:
- **Short posts** (< ~70 words or no `<!--more-->` marker): displayed in full on homepage
- **Long posts**: show excerpt with "read more" link

This avoids the "every post must be an essay" feel of traditional blog layouts.

### Custom theme (no pre-built theme)

We build layouts from scratch instead of using a Hugo theme. Reasons:
- Full control over the Simon Willison-style preview layout
- Minimal code (~400-600 lines total)
- No upstream theme dependency to maintain

### No comments

Skipped for now. Can add later (e.g. GitHub Discussions, giscus) if needed.

### No content migration (yet)

Old posts from fastai/fast_template blog are already Markdown. Can copy them into `content/posts/` later with minimal changes.

## Hosting Details

### Cloudflare Pages

- Auto-deploys on push to `main`
- Build command: `hugo --minify`
- Build output directory: `public/`
- Hugo version set via environment variable `HUGO_VERSION`

### Custom Domain Setup (when ready)

1. Register `binpord.com` on Cloudflare Registrar
2. In Cloudflare Pages project settings, add custom domain `binpord.com`
3. DNS records are auto-configured since both are on Cloudflare
4. SSL certificate is auto-provisioned

## Security

Minimal attack surface — static HTML/CSS/JS served from Cloudflare CDN:
- No server, database, or user input processing
- SSL/TLS handled by Cloudflare (automatic)
- DDoS protection included in Cloudflare free tier
- Only risk: don't commit secrets to the repo (there shouldn't be any)

## RSS

Hugo generates RSS (`/index.xml`) automatically with zero configuration.
