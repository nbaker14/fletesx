# FletesX.com — Landing Page Package

A single-page marketing site for **FletesX**, a logistics coordination platform for transport operators. The site positions FletesX as a control center for operators coordinating both their own fleet and subcontracted carriers, with a WhatsApp CTA for demo requests.

## What's in this package

```
fletesx-package/
├── index.html              ← The full landing page (self-contained HTML + CSS)
├── assets/
│   ├── logo.png            ← FletesX wordmark (tagline cropped out)
│   ├── truck.jpg           ← Hero visual — branded truck on highway
│   └── icon.png            ← Favicon / app icon
├── README.md               ← This file
└── CLAUDE_CODE_PROMPT.md   ← Drop-in prompt for Claude Code to scaffold + deploy
```

## Quick local preview

The site uses standard relative paths, so it needs to be served (not opened directly via `file://` in some browsers). Easiest way:

```bash
cd fletesx-package
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just drag the folder into Netlify Drop, Vercel, Cloudflare Pages, etc.

## Key positioning (don't accidentally regress this)

- **Tagline:** "Un solo panel para tu flota y tus terceros."
- **What FletesX is:** control center / dashboard for operators
- **What FletesX is NOT:** a carrier, a freight broker, a marketplace
- The retired tagline "Llevamos tu carga más lejos" should NOT appear anywhere in copy

## Demo request flow

The WhatsApp button links to:
```
https://wa.me/593998055872?text=Estoy%20interesado%20en%20un%20demo%20de%20FletesX
```

Phone: **+593 99 805 5872**

## Brand colors

| Token       | Hex      | Use                          |
|-------------|----------|------------------------------|
| Navy        | `#122a5c` | Primary wordmark / surfaces  |
| Navy deep   | `#0a1838` | Background                   |
| Orange      | `#f57f20` | Accent / road / arrow        |
| Amber       | `#fbb040` | Gradient underline accent    |
| Cream       | `#f5efe2` | Body text on dark            |
| WhatsApp    | `#25D366` | CTA button                   |

## Fonts

- **Archivo** (Google Fonts) — display + body
- **JetBrains Mono** (Google Fonts) — labels / eyebrow text
