---
name: page-rendering
description: How pages are rendered and cached in Next.js App Router apps built the J way. Says when a page is SSG, ISR or SSR, how [slug] pages are generated, how revalidate times are chosen, how server fetches behave when the backend can't be reached (during next build and on the live server), and how pages are rebuilt right after an edit. Use when adding or changing a page, route handler or sitemap that shows backend or database data, when choosing revalidate, generateStaticParams, dynamicParams, force-dynamic or revalidatePath, when saving data that public pages show, when a page is stale, empty, slow or unexpectedly dynamic, or when a build fails because the backend is unreachable, even if the request never says "SSR", "ISR" or "caching".
---

# Page Rendering

Public pages are saved on the server and sent to everyone (SSG or ISR). SSR is only for pages that differ per request.

## Pick the mode

Use the first row that fits.

| The page shows                                                   | Mode | How                                                                                                                  |
| ---------------------------------------------------------------- | ---- | -------------------------------------------------------------------------------------------------------------------- |
| Something different per request (signed-in user, cookies, query) | SSR  | Read it on the server. In a signed-in area, export `dynamic = 'force-dynamic'` once, in the layout around its pages. |
| Backend or database data, the same for everyone                  | ISR  | `export const revalidate = <seconds>`                                                                                |
| Only content that lives in the code                              | SSG  | Export nothing                                                                                                       |

A form, filter or calculator doesn't change the mode. Keep the page SSG or ISR and put a small client component inside it.

## `[slug]` pages

- Fixed list in the code: `generateStaticParams` returns every slug, with `export const dynamicParams = false`, so any other slug is a 404.
- List from a backend or database: return the slugs known now and leave `dynamicParams` alone. A new slug is rendered on its first visit, then saved.
- Always export `generateStaticParams`, even if it returns `[]`. Without it the page is SSR.

## Revalidate times

- The developer decides the times. If they haven't given one for the data, and the project doesn't already set one for it, ask before writing the page.
- Suggest these fallbacks when you ask, and use them only if the developer gives no value: 1 hour (`3600`) for lists, detail pages and the sitemap, 6 hours (`21600`) for "latest" sections, 1 week (`604800`) for slow-moving stats. Say which ones you used.
- Write a plain number. An import or `60 * 60` fails the build.
- The lowest time on a page wins, whether it comes from the page or from one of its fetches. Shared fetch functions therefore take `revalidate` as a parameter.

## Fetching

Every ISR page gets its backend data through one function. During `next build` a failed fetch returns empty data, so a CI/CD runner the backend refuses can still build. On the live server it throws, so Next keeps the last good page and tries again on a later visit (it waits 30 seconds at most).

```ts
// src/server/lib/env.ts
// Next sets NEXT_PHASE to this value only while `next build` runs.
export const isBuildTime = process.env.NEXT_PHASE === "phase-production-build";

// src/server/lib/backend.ts
// Returns null when the backend answers 404, and `empty` when a fetch fails during the build.
export async function fetchBackend<T>(
  path: string,
  revalidate: number,
  empty: T,
): Promise<T | null> {
  try {
    const res = await fetch(`${backendUrl}${path}`, {
      // Pages from the build may be empty: let the first visit rebuild them.
      next: { revalidate: isBuildTime ? 1 : revalidate },
      signal: AbortSignal.timeout(10_000),
    });
    if (res.status === 404) return null;
    if (!res.ok) throw new Error(`${path} returned ${res.status}`);
    return await res.json();
  } catch (error) {
    if (!isBuildTime) throw error;
    console.error(error);
    return empty;
  }
}
```

- The first visitor after a deploy can get an empty page. A `useClientFallback(initial, load)` hook in `src/client/hooks/` covers it: it returns `initial`, and if that is empty it calls `load` once after mount and shows the result. Use it only for data the browser is allowed to fetch.
- Use `undefined` as `empty` for a single item, so a failed fetch (`undefined`) differs from a 404 (`null`). Call `notFound()` only for `null`.
- If CI/CD can reach the backend, pages are full from the start, so prefer that. If it can't, have the deploy script request each ISR page once after the restart.
- Database queries follow the same rules: wrap the query in `unstable_cache` with `revalidate: isBuildTime ? 1 : revalidate`, and put the same `try`/`catch` around that call, not inside it. If `generateMetadata` and the page run the same query, wrap it in React `cache`. Cached `fetch` calls don't need that.
- Load independent data with `Promise.all`.

## Rebuild right after an edit

- Write one function per entity, such as `revalidateProducts()` in `src/server/lib/revalidate.ts`. It calls `revalidatePath` for every page that shows the entity, in every language. To find those pages, search for the callers of its fetch functions.
- Call it from the create, update and delete actions, only after the save succeeds. `revalidatePath` deletes the saved page, so if the backend is down at that moment, visitors get the error page instead of the last good one.
- For a `[slug]` page, pass the file path with its route group: `revalidatePath('/(en)/product/[slug]', 'page')`. Without the group it silently does nothing.

## Keep pages SSG or ISR

- No `cookies()` or `headers()` in a root layout: it turns every page into SSR. Load the navbar's signed-in state in the browser.
- No `searchParams` prop just for filters or tabs. Use `useSearchParams` in a client component inside `<Suspense>`.
- No CSP nonces, which need SSR on every page.
- The server HTML holds the real text and numbers, for crawlers. Animations such as count-ups start after load.

## Check it

`next build` lists every route: `○` and `●` are saved pages (SSG or ISR), `ƒ` is SSR. Any `ƒ` must be there on purpose. Test revalidate times with `next start`, because `next dev` never saves pages.

## Existing projects

If `cacheComponents` is on in `next.config.ts`, the `revalidate`, `dynamic` and `dynamicParams` exports fail the build. Use `"use cache"` with `cacheLife` there. Don't turn it on as part of another task.
