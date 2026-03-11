# Template: Astro Site

Starter repo for **Astro-based marketing websites, brochure sites, and local business pages**.

This template is meant for projects where the goal is to ship a fast, clean, SEO-friendly website without turning a simple website into a fake app.

## What this template is for

Use this when you are building:
- local business websites
- company / brochure sites
- landing pages
- SEO-first websites
- smaller content-led websites
- campaigns where performance and clarity matter

## What this template includes

- Astro baseline with simple page structure
- reusable layout, header and footer
- basic homepage, about page and contact page
- SEO-ready metadata in the layout
- Tailwind-ready setup
- simple and clean project structure
- favicon placeholder
- README and deployment guidance baseline

## Tech stack

- Astro
- Tailwind CSS
- Static output approach
- Ready-to-run npm workflow

## Project structure

```text
src/
  components/
  layouts/
  pages/
  styles/
public/
  favicon.svg
```

## Pages included

### `/`
- starter homepage
- hero section
- primary and secondary CTA

### `/about`
- about page placeholder
- space for positioning, offer and trust-building

### `/contact`
- simple contact page baseline
- starter form UI to replace with real lead flow

## Install and run

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## How to use this template

Before first real project commit, replace:
- site title
- brand name
- domain
- description metadata
- navigation labels
- CTA labels and targets
- footer text
- placeholder contact flow

## SEO baseline

This template already includes a minimal SEO baseline in the layout:
- page title
- meta description
- robots meta
- Open Graph title/description/type

For a real project, you should usually extend it with:
- canonical URLs
- real OG image
- schema markup
- robots.txt
- sitemap setup
- page-specific metadata

## Deployment notes

This template is a good fit when the site will be:
- hosted statically
- uploaded manually via filemanager
- deployed through simple CI/CD
- pushed to lightweight hosting without app/server complexity

If needed, add `site.zip` instructions to the project README of the actual client site.

## When not to use this template

Do **not** use this if the project is clearly becoming:
- a dashboard
- a client portal
- a product with authentication
- a highly interactive app
- something that needs complex client-side state

That is where Next / React or a backend-led stack is the better move.

## Opinionated rule

If it is "just a website", this is probably the right default.

---

**Template type:** Astro marketing / business site starter  
**Made for:** fast, clear, SEO-conscious websites
