# Client API

Framework-agnostic client exported from `@velafa/cms-sdk`.

## `createCmsClient(config)`

```ts
import { createCmsClient } from "@velafa/cms-sdk";

const cms = createCmsClient({
  baseUrl: "https://atlas.example.com",
  siteId: "site_…",
  envId: "env_…",
  defaultLocale: "en-gb", // optional
  // fetch: customFetch,  // optional override (tests, agents)
});
```

| Option | Required | Description |
|--------|----------|-------------|
| `baseUrl` | Yes | Atlas origin without trailing slash |
| `siteId` | Yes | Site id |
| `envId` | Yes | Environment id |
| `defaultLocale` | No | Used when a method omits `locale` |
| `fetch` | No | Defaults to global `fetch` |

Missing `baseUrl` / `siteId` / `envId` throws `CmsApiError` with code `VALIDATION_FAILED`.

`cms.config` exposes a readonly copy of `baseUrl`, `siteId`, `envId`, and `defaultLocale`.

## Request options

Every method accepts optional fetch passthrough options (useful under Next.js RSC, where `fetch` is patched):

```ts
type CmsRequestOptions = {
  cache?: RequestCache; // e.g. "force-cache" | "no-store"
  next?: {
    revalidate?: number | false;
    tags?: string[];
  };
  signal?: AbortSignal;
};

type LocaleOptions = CmsRequestOptions & {
  locale?: string;
};
```

See [Caching](./caching.md).

## Envelope vs raw bodies

JSON endpoints (`resolve`, `getDataFeed`, `getForm`, `submitForm`) return Atlas’s envelope:

```json
{ "success": true, "message": "Route resolved.", "data": { … } }
```

The client **unwraps `data`** and returns it. On `success: false` (or non-OK HTTP with an envelope), it throws `CmsApiError`.

Artifact endpoints (`getSitemap`, `getLlmsTxt`, `getLlmsFullTxt`, `getRobotsTxt`) return **raw strings** (XML / plain text), not an envelope.

## `resolve(path, options?)`

**Atlas:** `GET /public/sites/:siteId/envs/:envId/resolve?path=&locale=`

```ts
const result = await cms.resolve("/");
const article = await cms.resolve("/blog/hello-world", {
  locale: "nl-nl",
  next: { revalidate: 60, tags: ["cms"] },
});
```

| Param | Notes |
|-------|--------|
| `path` | Must include leading slash (`/about`). Required by Atlas. |
| `options.locale` | Optional; falls back to `defaultLocale`, then Atlas site default. |

**Returns:** `ResolveResult` (`page`, `template`, `entry?`, `entries?`, `seo?`).

- Collection **detail** routes set `entry`.
- Collection **listing** routes (path without `:slug`) set `entries` to published entries for that page’s collection.
- `seo.ogImage` / `seo.ogImageAlt` are **already merged** by Atlas: page SEO → entry SEO → site default OG for the env’s pinned version.

**Common errors:** `RESOLVE_NOT_FOUND` (404), `ENVIRONMENT_NOT_FOUND`, `VALIDATION_FAILED` (missing path).

### Examples

Homepage:

```ts
const home = await cms.resolve("/");
// home.template.layoutPreset → e.g. "landing" or "content-page"
// home.seo?.ogImage → page OG or site default when unset
```

Collection listing:

```ts
const blogs = await cms.resolve("/blogs");
// blogs.entries → published blog entries (when page is a collection listing)
```

Collection detail (slug page):

```ts
const post = await cms.resolve("/blog/hello-world");
// post.entry is set; post.seo.ogImage is page/entry SEO or site default
```

## `listEntries(collectionId, options?)`

**Atlas:** `GET /public/sites/:siteId/envs/:envId/collections/:collectionId/entries?locale=`

```ts
const entries = await cms.listEntries("col_…", {
  locale: "en-mt",
  next: { revalidate: 60, tags: ["cms"] },
});
```

**Returns:** published `Entry[]` for the environment’s pinned version and locale.

**Common errors:** `COLLECTION_NOT_FOUND` (404), `ENVIRONMENT_NOT_FOUND`, `RESOLVE_NOT_FOUND` (unknown locale).

## `getDataFeed(key, options?)`

**Atlas:** `GET /public/sites/:siteId/data-feeds/:key?locale=`

```ts
const nav = await cms.getDataFeed("header-nav", { locale: "en-gb" });
// nav.data → Record<string, unknown>
```

**Returns:** `DataFeed`.

**Common errors:** `DATA_FEED_NOT_FOUND` (404).

Note: data feeds are **not** scoped to `envId` in the URL (site + key + locale only).

## `getSiteSettings(options?)`

**Atlas:** `GET /public/sites/:siteId/envs/:envId/settings`

```ts
const settings = await cms.getSiteSettings({
  next: { revalidate: 60, tags: ["cms"] },
});
// settings.favicons → [{ format, url }, …]
// settings.defaultOgImageUrl / defaultOgImageAlt → site default OG for the pinned version
```

**Returns:** `PublicSiteSettings` for the configured environment’s pinned version (favicons with CDN URLs; optional default OG). Empty `favicons` when none are configured.

**Common errors:** `ENVIRONMENT_NOT_FOUND`.

Use this for layout chrome (icons / default OG). Per-page OG still comes from `resolve().seo` (already merged with this default).

## Forms

Public forms are **site-scoped** (not env-pinned). Notification settings are never returned on the public shape.

### `getForm(formId, options?)`

**Atlas:** `GET /public/sites/:siteId/forms/:formId`

```ts
const form = await cms.getForm("form_…");
// form.fields → FormField[]
// form.honeypotFieldKey → include as an empty hidden input when submitting
// form.successMessage → optional UI copy after a successful submit
```

**Returns:** `Form` (`id`, `siteId`, `name`, `slug`, `fields`, `successMessage?`, `honeypotFieldKey`).

**Common errors:** `FORM_NOT_FOUND` (404).

### `submitForm(formId, data, options?)`

**Atlas:** `POST /public/sites/:siteId/forms/:formId/submissions`

```ts
import { createFormSubmissionTimer } from "@velafa/cms-sdk";

const timer = createFormSubmissionTimer();
// …user fills the form …

const result = await cms.submitForm(
  form.id,
  {
    name: "Ada",
    email: "ada@example.com",
    [form.honeypotFieldKey]: "",
  },
  {
    ...timer,
    sourceUrl: "https://www.example.com/contact",
  },
);
```

| Param | Notes |
|-------|--------|
| `data` | Field values keyed by `FormField.key` (plus empty honeypot) |
| `options.startedAt` | From `createFormSubmissionTimer()` — Atlas may silently accept suspiciously fast submits |
| `options.sourceUrl` | Optional page URL where the form was submitted |

**Returns:** `FormSubmitResult` — a full submission, or `{ id, accepted: true }` when Atlas silently accepts (honeypot / too-fast).

**Common errors:** `SUBMISSION_FORM_NOT_FOUND` (404), `SUBMISSION_VALIDATION_FAILED` (400), `SUBMISSION_RATE_LIMITED` (429).

Browser-direct POSTs are CORS-enabled for allowed origins (see [Concepts](./concepts.md)). Prefer a Next.js route handler when you want to keep Atlas URLs off the client.

## Spotify (reserved data feed keys)

When Spotify is connected and linked on a site, Atlas serves reserved keys via `getDataFeed`. No separate Spotify client methods.

```ts
import { SPOTIFY_LIVE_KEY } from "@velafa/cms-sdk";

const now = await cms.getDataFeed(SPOTIFY_LIVE_KEY.CURRENTLY_PLAYING, {
  next: { revalidate: 15 },
});
// now.data → { isPlaying, progressMs?, track? }

const tops = await cms.getDataFeed(SPOTIFY_LIVE_KEY.TOP_TRACKS_THIS_YEAR);
// tops.data → { range, spotifyTimeRange, items }
```

Keys: `spotify-currently-playing`, `spotify-top-tracks-all-time`, `spotify-top-tracks-this-year`, `spotify-top-artists-all-time`, `spotify-top-artists-this-year`, `spotify-top-genres-all-time`, `spotify-top-genres-this-year`.

`this_year` maps to Spotify `medium_term` (~last 6 months), not a calendar year.

## `getSitemap(options?)`

**Atlas:** `GET /public/sites/:siteId/envs/:envId/sitemap.xml`

```ts
const xml = await cms.getSitemap({ next: { revalidate: 3600 } });
// string — application/xml body
```

**Common errors:** `ARTIFACT_NOT_FOUND` if never published.

For Next.js, prefer [`sitemapResponse`](./nextjs.md) so you return a proper `Response` from a route handler.

## `getLlmsTxt(options?)`

**Atlas:** `GET /public/sites/:siteId/envs/:envId/llms.txt`

```ts
const text = await cms.getLlmsTxt();
```

**Common errors:** `ARTIFACT_NOT_FOUND` if never published.

## `getLlmsFullTxt(options?)`

**Atlas:** `GET /public/sites/:siteId/envs/:envId/llms-full.txt`

```ts
const text = await cms.getLlmsFullTxt();
```

Longer dump with titles, URLs, and SEO descriptions. Same include rules as `llms.txt`.

**Common errors:** `ARTIFACT_NOT_FOUND` if never published.

## `getRobotsTxt(options?)`

**Atlas:** `GET /public/sites/:siteId/envs/:envId/robots.txt`

```ts
const text = await cms.getRobotsTxt();
```

Published `Allow: /` robots file pointing at the site sitemap. Prefer [`robotsTxtResponse`](./nextjs.md) in Next.js.

**Common errors:** `ARTIFACT_NOT_FOUND` if never published.

## Error handling

```ts
import { CmsApiError, isResolveNotFound } from "@velafa/cms-sdk";

try {
  await cms.resolve("/missing");
} catch (error) {
  if (isResolveNotFound(error)) {
    // show 404
  } else if (error instanceof CmsApiError) {
    console.error(error.status, error.code, error.message);
  } else {
    throw error;
  }
}
```

Full code list: [Errors](./errors.md).
