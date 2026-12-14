# PLUNZ home

The public hub at [www.plu.nz](https://www.plu.nz/) introduces PLUNZ and its applications. Capture and Split link to their live applications; Lounge and Nexus link to their download pages. Concepts without a public app are kept off the portfolio.

The interface follows the browser language for English, Portuguese, and Spanish, falls back to English, and offers a language selector. An explicit choice is shared with PLUNZ web apps on `plu.nz` in the same browser.

The shared [privacy policy](https://www.plu.nz/privacy) and [terms](https://www.plu.nz/terms) cover the current apps, with Capture-specific Google account and Drive disclosures. These routes are rendered by the static site and linked from its footer.

## Stack

SolidJS, TypeScript, Vite, the pinned `@plunz/storybook` component library, and Cloudflare Workers Static Assets. The Worker redirects `plu.nz` to the canonical `www.plu.nz` host. There are no runtime APIs, accounts, or analytics.

## Commands

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm check
pnpm build
pnpm deploy
```

`pnpm deploy` publishes to the PLUNZ Cloudflare account. The account and hostnames are declared in `wrangler.jsonc`.

## Design

This MVP uses the [visual identity proposal](https://github.com/plu-nz/.github/pull/2) pending approval. It uses the exact Tinta colors, a square PLUNZ mark, system fonts, and a restrained icon style. Review the proposal before changing shared rules.

Product names are decided individually. Keep portfolio cards limited to products with a live app or preview, and state their availability accurately.

The [source index](src/README.md) describes the UI and routing. The [public assets index](public/README.md) covers the logo and PWA icons, and the [workflow index](.github/workflows/README.md) covers CI. Shared context lives in [plu-nz/.github](https://github.com/plu-nz/.github).
