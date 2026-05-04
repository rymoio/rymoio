# rymo.io

Minimal personal portal. Astro + Maple Mono + Instrument Serif.

## Setup

```bash
npm install
npm run dev        # → localhost:4321
npm run build      # → dist/
```

## Fonts

Download [Maple Mono](https://github.com/subframe7536/maple-font/releases) and place these in `public/fonts/`:

```
public/fonts/
├── MapleMono-Regular.woff2
├── MapleMono-Light.woff2
└── MapleMono-Italic.woff2
```

Instrument Serif loads from Google Fonts automatically.

## Deploy to Cloudflare Pages

1. Push to GitHub
2. Cloudflare Pages → Create project → Connect repo
3. Build command: `npm run build`
4. Output directory: `dist`
5. Add custom domain: `rymo.io`

Or use the Cloudflare CLI:

```bash
npx wrangler pages deploy dist --project-name=rymo-io
```

## Customization

- **Palette**: Edit CSS variables in `src/layouts/Base.astro` under `:root`
- **Links**: Edit the `<nav>` in `src/pages/index.astro`
- **Tagline**: Change `sales · systems · writing` to whatever fits

## Structure

```
src/
├── layouts/
│   └── Base.astro     # Shell: meta, fonts, global styles
└── pages/
    └── index.astro    # The one page
public/
├── favicon.svg
└── fonts/             # ← you add Maple Mono here
```
