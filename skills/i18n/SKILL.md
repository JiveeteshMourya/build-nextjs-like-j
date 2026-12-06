---
name: i18n
description: How multilingual Next.js App Router apps built the J way manage content. One primary language is served at "/" and each secondary language under "/<locale>/" with slugs in its own language. Each language has its own route group in src/app, all copy lives in src/client/i18n/<locale>/, the URL is the only language state (no state store, and a cookie only where the URL can't carry the language), and business constants are imported, never retyped. Use when adding or editing a page, copy, metadata, a link, the language switcher, the sitemap or hreflang in a multilingual app, when adding a language, or whenever user-facing text is written, even if the request never says "translation" or "i18n".
---

# Internationalization

Every rule here works for any set of languages. "Primary" and "secondary" are roles set in the locale config, not particular languages. The examples use nl as primary and en as secondary.

```text
src/
├── app/
│   ├── (nl)/                        primary language group
│   │   ├── layout.tsx               root layout: <html lang="nl">
│   │   ├── page.tsx                 example.com/
│   │   └── diensten/page.tsx        example.com/diensten
│   └── (en)/                        one group per secondary language
│       ├── layout.tsx               root layout: <html lang="en">
│       └── en/                      plain folder: the URL prefix
│           ├── page.tsx             example.com/en
│           └── services/page.tsx    example.com/en/services
├── client/i18n/
│   ├── nl/                          primary: its files define each content type
│   │   ├── common.ts                navbar, footer, shared labels
│   │   └── services.ts              one file per feature, with its metadata
│   └── en/                          the same files as nl/, typed against them
└── shared/constants/
    ├── locales.ts                   locales, primary, BCP 47 tag, dir, Locale type
    ├── routes.ts                    route registry: page id → path in each locale
    └── business.ts                  business facts, site URL, third-party URLs
```

## Language state

- The URL is the language state. Each route group knows its locale at build time, so pages stay static. Server parents pass `locale` and strings as props: the group's root layout passes them to the navbar, footer and switcher, and page shells pass them to the feature page.
- The language switcher holds no state. It only navigates (see URLs and routes).
- Don't store the language anywhere else: no cookie, and no Redux, Zustand, Context or web storage. `global-not-found` and `global-error` read it from the path prefix.
- The only exception is a language the URL can't carry: one URL serving several languages, or a language-neutral route (email, dashboard) that must follow the visitor's choice. Then keep it in a cookie, never in a state store unless the developer explicitly asks.
- The proxy never redirects based on language (cookie or `Accept-Language`). Crawlers send neither, and a shared link must open in the language it names.

## URLs and routes

- The primary language lives at `/` with no prefix. Each secondary lives at `/<locale>/`, with slugs in its own language: `/diensten` ↔ `/en/services`.
- Every page has a stable id in `routes.ts` that maps to its path in every locale (`Record<Locale, string>`). That registry is the only source for nav links, the switcher, canonical URLs, hreflang and the sitemap. Never hard-code an internal path, and never pair pages by array or key order.
- Content with dynamic slugs (services, cities, categories) gives each entry a stable id and one slug per locale. Each group's `generateStaticParams` reads its own locale's slugs.
- The language switcher looks up the current page's id and navigates to the same id in the target locale. If the page has no counterpart, it goes to the target locale's home.

## Page shells

- Each language group holds its own page shells. A shell imports its own locale's content, builds metadata from it, and renders the feature's `<feature>-page.tsx` (shared by all languages) with `content` and `locale` props. It has no markup, strings or logic of its own.
- Each group has its own root layout, which sets `<html lang dir>` from `locales.ts`. There is no `app/layout.tsx`.

## Content files

- All user-facing text lives in `src/client/i18n/<locale>/`, one file per feature: copy, metadata, alt text, aria labels and JSON-LD strings. No strings in components or shells, no `locale === 'x' ? … : …`, and no booleans like `isNl`.
- The primary file's export defines the type. Each secondary file `satisfies` it, so a missing or extra key fails `tsc`.
- Strings are plain text with named placeholders (`{count}`) filled by one shared helper. No HTML inside strings; rich text is stored as structured parts.
- Dates, numbers and currency go through `Intl` with the locale's BCP 47 tag from `locales.ts`, never a hard-coded tag.

## Constants

- Business facts (name, email, phone, address, registration numbers), the site URL and every third-party URL (social, reviews, booking, maps) live in `src/shared/constants/business.ts`.
- Translation files import these constants and interpolate them. Never retype a value in copy.

## SEO

- Metadata comes from the locale's content file, through one shared helper. It adds the canonical URL plus `alternates.languages` for every locale, with `x-default` pointing to the primary, all built from the route registry.
- `sitemap.ts` lists every locale's URL for each page, with the same alternates.

## Adding a language

1. Add it to `locales.ts`.
2. Copy `i18n/<primary>/` to `i18n/<new>/` and translate it. `tsc` flags any gaps.
3. Add `app/(<new>)/layout.tsx` and the page shells under `app/(<new>)/<new>/`.
4. Add its slugs to `routes.ts`. The `Record<Locale, …>` types flag every one that is missing.

## Existing projects

Follow these rules in new projects. If an existing project does i18n differently (for example a store-based locale, `{ en, nl }` objects in one file, or several route maps), keep its pattern for small edits. Propose the migration instead of mixing the two designs.
