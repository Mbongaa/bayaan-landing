# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
npm run dev      # Start dev server on http://localhost:3000
npm run build    # Production build
npm start        # Start production server
npm run lint     # Run Next.js ESLint
```

No test runner is configured. Manual testing pages exist at `/test-mobile` and `/debug`.

## What This Project Is

Bayaan Landing is a marketing landing page for Bayaan — a real-time sermon translation platform for mosques. Built with Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, and Framer Motion. Uses Shadcn UI components (button, card, badge installed).

## Architecture

### Mobile/Desktop Split Pattern

The most important architectural pattern: every major section has separate desktop and mobile versions, connected through wrapper components.

```
Hero.tsx          → Desktop version (DO NOT edit for mobile changes)
Hero.mobile.tsx   → Mobile version (edit freely)
HeroWrapper.tsx   → Picks which to render based on useIsMobile()
```

**How it works:**
- `hooks/useIsMobile.ts` checks `window.innerWidth < 768px`, returns `null` during SSR
- Wrappers use `next/dynamic` with `ssr: false` for both versions
- Wrappers return `null` while device type is unknown (prevents hydration mismatch)
- `app/page.tsx` imports wrappers, not sections directly

**All split sections:** Hero, Anecdote, Features, UseCases, Testimonials, Pricing, CTA, Footer. Navigation has its own split (`DesktopNavigation.tsx` / `MobileNavigation.tsx`) without a wrapper.

**To add a new mobile split:** Copy the section to `SectionName.mobile.tsx`, create a wrapper in `components/wrappers/`, update `app/page.tsx` to use the wrapper.

### Page Composition

`app/page.tsx` renders sections in order: Navigation → HeroFullscreen → Hero → Anecdote → Features → UseCases → Testimonials → Pricing → CTA → Footer. HeroFullscreen is desktop-only (hidden via `hidden lg:block` CSS).

### Translation System

Custom i18n implementation (not using next-intl despite it being installed):

- `lib/translations/types.ts` — `TranslationStructure` interface defining all translatable strings
- `lib/translations/en.ts` — Complete English translations (source of truth)
- `lib/translations/ar.ts`, `nl.ts` — Arabic and Dutch (partial, many `'TODO'` placeholders)
- `lib/translations/utils.ts` — Dot-notation path resolver, RTL detection, variable interpolation
- `contexts/LanguageContext.tsx` — Global language state with localStorage persistence
- `hooks/useTranslation.ts` — Returns a `t()` function for components

Arabic triggers automatic RTL layout. Language selection persists via localStorage and updates `document.dir`.

### Component Organization

- `components/sections/` — Full page sections (Hero, Features, Pricing, etc.)
- `components/wrappers/` — Mobile/desktop conditional renderers
- `components/shared/` — Navigation, Footer, LanguageSelector
- `components/preview/` — Product demo mockups (CameraPreview, TranscriptionTicker, TranslationCards, PublicDisplayPreview) with corresponding `*Demo.tsx` wrappers and `demoData.ts`
- `components/ui/` — Shadcn UI primitives

### Styling

- Tailwind CSS with Islamic-inspired theme: emerald greens (`#0a3a3a`), gold accents (`#d4a574`), warm cream backgrounds (`#fdf1f4`)
- Custom fonts: Poppins (Latin), Noto Sans Arabic
- CSS custom properties for theming in `app/globals.css`
- Custom utility classes: `.gradient-islamic`, `.gradient-gold`, `.islamic-pattern`, `.card-hover`
- `lib/utils.ts` exports `cn()` (clsx + tailwind-merge)

### Path Aliases

`@/*` maps to project root. Example: `import { cn } from "@/lib/utils"`.
