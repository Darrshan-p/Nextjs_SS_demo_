# SOFSCRIPT website (Next.js)

The SOFSCRIPT marketing site, migrated from the single-file preview build (`legacy/index.html`)
to Next.js 16 (App Router, React 19, TypeScript). Content, class names, styles and assets are
carried over unchanged; the behaviour of `site.js`, `v4.js` and `aura-blob.js` is now React.

```bash
npm install
npm run dev        # http://localhost:3000
npm run lint
npm run typecheck  # tsc --noEmit
npm run build && npm start
```

## Routes

| Path | Legacy hash route |
|---|---|
| `/` | `#home` |
| `/about` | `#about` |
| `/solutions` (`/services` redirects here) | `#solutions` |
| `/solutions/hospital-operations`, `clinical-documentation`, `laboratory`, `pharmacy-inventory`, `billing-revenue`, `interoperability` | `#sol-*` |
| `/products` | `#products` |
| `/products/hmis`, `lis`, `mobile`, `totem`, `slate`, `inventory-basket`, `lite` | `#careworks-hmis` … |
| `/industries`, `/resources`, `/contact`, `/design-system` | same names |

All pages are statically prerendered. `/api/contact` is the only server route. The legacy site
has no "Services" section; its equivalent is **Solutions**, so `/services` permanently
redirects to `/solutions`.

## Structure

```
src/
  app/                 routes (page.tsx per route: metadata + page content), layout, template,
                       not-found, error, sitemap, robots, icon, api/contact
  content/pages/       page markup, one server component per route (generated, see below)
  content/navigation.ts header, drawer and footer links
  components/
    layout/            Header, Navigation (mega menus), MobileMenu (drawer), Footer, Logo
    ui/                Tabs (the one tab system), Accordion, Modal, ThemeToggle, BackToTop
    effects/           HeroAura, ScrollReveal, Parallax, CardGlow, SplitText, IntroOverlay,
                       RouteTransition
    sections/          ContactForm, ProductFinder, generated/ (EditionPicker, ProductIndex)
    react-bits/        AuraBlob (interim renderer, see "Hero aura")
  hooks/               usePrefersReducedMotion, useCursorPreview
  lib/                 routes, metadata, theme boot script, contact validation
  styles/              tokens.css, site.css, editorial.css, v3.css, v4.css (legacy, cascade
                       order kept), pages.css, intro.css, components.css (additions)
  assets/img/          photos (served through next/image: AVIF/WebP, responsive sizes, blur)
legacy/                the original files, kept for reference; legacy/tools/convert.mjs
```

Only components that need the browser are client components; every page body is a server
component.

### Page content and the converter

`src/content/pages/*.tsx`, the route `page.tsx` files, `src/lib/routes.ts`,
`src/components/layout/Logo.tsx` and `src/components/sections/generated/*` were produced from
`legacy/index.html` by `npm run migrate:legacy` (`legacy/tools/convert.mjs`). They are now the
source of truth: **edit them directly**. Re-running the converter overwrites them.

## Theme

Light and dark use the semantic tokens in `tokens.css` (primitive 0–950 scales, 500 = base).
The inline boot script (`src/lib/theme.ts`) applies the saved choice or the OS preference to
`<html data-theme>` before first paint, so there is no flash. The toggle saves to
`localStorage` (`sofscript-theme`); with no saved choice, OS changes are followed.

## Motion

All reveal and scroll motion is class-based CSS driven by IntersectionObserver
(`ScrollReveal`, `Parallax`) or one rAF per frame; nothing re-renders React on scroll.
`prefers-reduced-motion` shows everything immediately, stops parallax and the aura, and turns
CSS animation off (`site.css`). The intro overlay plays once per full page load.

## Hero aura (React Bits Pro)

`<HeroAura>` (layout) is the only aura on the site: one fixed layer behind the page that fades
and shrinks continuously as the current page's hero scrolls away (smoothstep, no jumps),
pauses rendering when the hero is off screen, and draws one still frame for reduced motion.
Colours are the brand tokens Accent → Mulberry → Indigo (500).

**React Bits Pro is not installed yet.** The licence key was not available during the
migration, so `src/components/react-bits/AuraBlob.tsx` is a React port of the site's existing
WebGL aura that accepts the React Bits `<AuraBlob>` prop names. The old CSS blobs and
`aura-blob.js` were removed, so there is a single implementation. To switch:

1. Put `REACTBITS_LICENSE_KEY` in `.env.local`.
2. `npx react-bits-pro init` (registers the React Bits registries in `components.json`).
3. `npx shadcn@latest add @reactbits-starter/aura-blob-css` (the `-css` variant needs no Tailwind).
4. Import the installed component in `src/components/effects/HeroAura.tsx`, replace `CONFIG`
   with the configurator values kept in the comment above it (pass `backgroundColor="transparent"`),
   and delete the interim port.

## Contact form

`ContactForm` keeps the original fields, labels, messages and validation rules (shared with
the server in `src/lib/contact.ts`). It posts to `/api/contact`, which validates again and
forwards JSON to `CONTACT_WEBHOOK_URL` (optional Bearer `CONTACT_WEBHOOK_TOKEN`).
**Without `CONTACT_WEBHOOK_URL` the API answers 503 and the form shows a delivery error with
the phone number and email; it never reports a false success.** A hidden honeypot field
drops simple bots. See `.env.example`.

## Before launch

- Photos in `src/assets/img/` are AI-generated 1024 px placeholders marked "Dummy image"
  (full-size originals and the slot list are in `legacy/CHANGES.md`). Replace the files, then
  delete the `.ph--photo::after` chip rule in `v4.css`.
- Product visuals are illustrative interfaces labelled "Sample data"; swap for approved
  screenshots if preferred (each slot keeps its brief as a comment).
- Contact success message: the legacy copy described a preview build, so the success text
  ("Thank you. A CAREWORKS® specialist will contact you…") is new and needs approval.
- Pattern tiles: the legacy CSS referenced `assets/patterns/*.svg`, which were never supplied
  and are used by no page; those dead rules were removed.
