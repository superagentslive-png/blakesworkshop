# Blake's Workshop website

This repo is the website for **blakesworkshop.com**. It's owned by Blake. When Blake asks for changes, make them here.

## How the site works

- It's a plain static website: `index.html` plus any other `.html`, `.css`, image, and `.js` files you add. No build step, no framework, no server code.
- It's hosted free on **GitHub Pages** from the `main` branch. Every commit pushed to `main` goes live on https://blakesworkshop.com within about a minute.
- The `CNAME` file holds the domain name. **Never delete or edit `CNAME`**, or the site stops loading at blakesworkshop.com.
- The repo is public, so anyone can read these files. Never put passwords, API keys, or private info in it.

## Working with Blake

- Blake is building this himself by asking Claude for changes in plain English. Assume he is not a developer: explain what you changed in a sentence or two, without jargon.
- Before a big redesign, describe the plan in a sentence and check it matches what he wants.
- After pushing, tell him the change will show on blakesworkshop.com in about a minute, and that he may need to refresh.
- Don't invent facts about his business (services, prices, hours, phone, address, reviews). Ask him. Placeholder text should obviously be placeholder text.

## Keep it findable on Google

The goal includes getting listed on Google (Google Business Profile and search). So:

- Every page needs a clear `<title>` and `<meta name="description">`, and a single `<h1>`.
- Use real text for important info (business name, what he does, area served, phone, email), not text baked into images.
- Keep the business **name, phone, and address/service area exactly the same** everywhere: on the site, on his Google Business Profile, and on any social profiles.
- Once Blake has his real business details, add `LocalBusiness` structured data (JSON-LD in a `<script type="application/ld+json">` tag) to the home page.
- Give images descriptive `alt` text and keep them reasonably small (under ~300 KB each).
- Make sure the site looks good on phones. Most visitors from Google Maps are on mobile.
- When adding pages, also add them to `sitemap.xml`.

## Style

The starter design uses a warm off-white background, near-black text, a burnt-orange accent (`#c4561c`), the Archivo Black font for headings, and Inter for body text. Blake can change any of this.
