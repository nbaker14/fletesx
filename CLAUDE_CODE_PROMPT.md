# Prompt — FletesX.com landing site

> **How to use:** Open this folder in Claude Code (`claude` from your terminal inside `fletesx-package/`, or open the folder in VS Code with the Claude Code extension). Paste everything below this line as your first message.

---

## What you're working with

This folder contains a finished single-page marketing site for **FletesX**, a SaaS product owned by Faroserv. The site is plain HTML + CSS — no build step, no framework, no dependencies. There's an `index.html` at the root and three brand images in `assets/`.

**The site is already built and working.** Your job is to help me (a) verify it renders correctly, (b) make any tweaks I ask for, and (c) get it deployed to a real host. Do not rebuild from scratch unless I explicitly ask you to.

## What FletesX is (positioning — do not regress this)

- FletesX is the **central control panel** for transport operators (e.g. Convector in Guayaquil) coordinating their own fleet **plus** subcontracted third-party carriers.
- FletesX is **not** a carrier, not a freight broker, not a marketplace.
- The audience is the **operator/dispatcher**, not the cargo owner and not the driver.
- The current tagline is: **"Un solo panel para tu flota y tus terceros."**
- An older tagline — **"Llevamos tu carga más lejos"** — has been retired. It must NOT appear anywhere in copy. The logo image was already cropped to remove it; if you ever regenerate the logo, keep it cropped.

## Brand

- **Colors:** navy `#122a5c`, deep navy `#0a1838`, orange `#f57f20`, amber `#fbb040`, cream `#f5efe2`, WhatsApp green `#25D366`
- **Fonts:** Archivo (display + body) and JetBrains Mono (labels), both from Google Fonts
- **Tone:** dark, refined, dispatcher-serious. Not playful, not corporate-bland.

## Demo request CTA (don't change unless I ask)

Both WhatsApp buttons must link to:
```
https://wa.me/593998055872?text=Estoy%20interesado%20en%20un%20demo%20de%20FletesX
```
Phone displayed: **+593 99 805 5872**

## First steps I'd like you to take

1. **Read `index.html` end-to-end** so you understand the structure, sections, and styles before changing anything.
2. **Confirm the assets are present:** `assets/logo.png`, `assets/truck.jpg`, `assets/icon.png`. The truck file MUST have a `.jpg` extension — the underlying file is a JPEG and browsers won't always render it if the extension lies.
3. **Start a local server** so I can preview:
   ```bash
   python3 -m http.server 8000
   ```
   Tell me to open `http://localhost:8000`.
4. **Ask me what I want to change before changing it.** Don't rewrite copy, restructure sections, or "improve" the design unprompted. This was deliberately built simple — additions need to earn their place.

## Things I might ask you to do next

- Add a small "Cómo funciona" section with a 3-step diagram
- Add a logo strip of clients (once we have permission to display any)
- Add Spanish-language SEO meta tags / Open Graph image
- Set up analytics (Plausible preferred over GA)
- Configure deployment to Cloudflare Pages, Netlify, or Vercel
- Wire up a custom domain (`fletesx.com`)
- Generate a proper Open Graph card (1200×630 PNG) using the truck image + the new tagline
- Build an English version at `/en` if we go international

## Deployment notes

This is a static site. Recommended hosts in order of preference:

1. **Cloudflare Pages** — free, fast CDN, free SSL, easy custom domain
2. **Netlify** — drag-and-drop deploy via netlify.com/drop is the fastest path to live
3. **Vercel** — same idea
4. **GitHub Pages** — fine if the repo is already on GitHub

When I say "deploy it," ask which host I want, then walk me through the actual commands or browser steps.

## Things to avoid

- Don't introduce a build step (no Vite, no Next.js, no Tailwind compile). This site stays buildless on purpose.
- Don't replace the inline `<style>` block with a separate CSS file unless I ask — keeping everything in one HTML file is intentional for portability.
- Don't add tracking pixels, third-party widgets, chat bubbles, cookie banners, or "Made with X" badges without asking.
- Don't translate the page to English unless I ask — the site is intentionally Spanish-only for the Ecuador market right now.

---

Once you've read `index.html` and confirmed the assets exist, give me a quick summary of the site's structure (sections in order, with one-line descriptions of each) and ask what I'd like to do next.
