# Concepts

How Velafa CMS public delivery works, and what this SDK is responsible for.

## Multi-tenancy model

```
Tenant
  └── Site (site_…)
        ├── Environments (env_…)  ← each pins a content version
        ├── Locales
        ├── Data feeds (public delivery is site-scoped by key/locale)
        ├── Forms (site-scoped public get + submit)
        └── Versioned content (templates, collections, entries, pages)
```

Public consumers always address a **site** + **environment**:

- `siteId` — opaque id (`site_…`)
- `envId` — opaque id (`env_…`)

There is **no public discovery API**. You configure these ids (and the API base URL) in your website’s environment variables. Knowing the ids is the capability; public routes do not use cookies, bearer tokens, or a `tenantId` header.

## Public vs admin

| Surface | Auth | Used by |
|---------|------|---------|
| `/public/sites/...` | None | This SDK / headless websites |
| Admin routes (`/sites/...`, `/auth/...`, …) | JWT cookie + `tenantId` | Velafa CMS admin |

Do not call admin APIs from a public website. Prefer **server-side** fetches (RSC, route handlers) for reads.

**Form submissions** are the first public **write** (`POST .../forms/:formId/submissions`). The API enables CORS for those public form routes using the site’s **Primary URL** (`domain`), each environment’s **domain**, and any extra **Allowed origins**. Browser-direct GETs for other public resources are still not the intended pattern — use the SDK from the server when possible.

## Resolve vs publish

**Resolve** (`GET .../resolve`) reads **published** content for the environment’s pinned version (or `latest`) from DynamoDB:

1. Load environment; must belong to `siteId`
2. Resolve locale (query param or site default)
3. Match a published page by path (static, listing, or dynamic `:slug` via template `routePattern`)
4. For collection detail routes, load the published entry by slug
5. Return `{ page, template, entry?, seo? }`

**Publish** writes S3 **artifacts** used by:

- `GET .../sitemap.xml`
- `GET .../llms.txt`
- `GET .../llms-full.txt`
- `GET .../robots.txt`

If an environment has never been published, those artifact endpoints return `ARTIFACT_NOT_FOUND` (404). Resolve can still work for content that exists in the pinned published version independently of whether you care about sitemap/llms.

## What resolve returns

```ts
type ResolveResult = {
  page: Page;         // path, type, sections, templateId, …
  template: Template; // layoutPreset, routePattern, kind, …
  entry?: Entry;      // present for collection detail routes
  entries?: Entry[];  // present for collection listing routes
  seo?: SeoFields;    // page → entry → site default OG already merged
};
```

Drive your UI from:

- `template.layoutPreset` — which layout/component set to render
- `page.type` — `static` | `collection` | `dynamic`
- `page.sections` / `entry.fields` / `entry.body` / `entry.sections` / `entries` — content payload (`ContentSection` is open `{ type, data }`; `SECTION_TYPE` presets are optional conventions)
- `seo.ogImage` — Open Graph for this path (falls back to site default when page/entry omit it)

## Site settings (env-pinned)

```ts
await cms.getSiteSettings();
// favicons[], defaultOgImageUrl?, defaultOgImageAlt?
```

Same pinned version as resolve. Use for favicons and the site default OG without resolving a page.

## Data feeds

Data feeds are **site-scoped** for public delivery (not env-pinned in the URL). Typical uses: header nav, footer, site-wide banners.

```ts
await cms.getDataFeed("header-nav", { locale: "en-gb" });
```

Lookup is exact on `(siteId, key, locale?)`. There is no documented automatic fallback to the default locale in the public data feed endpoint.

## Spotify (site-linked)

When Spotify is connected on a Velafa CMS user account and linked on a site, reserved keys serve listening data through the normal data feed API:

```ts
import { SPOTIFY_LIVE_KEY } from "@velafa/cms-sdk";

await cms.getDataFeed(SPOTIFY_LIVE_KEY.CURRENTLY_PLAYING);
await cms.getDataFeed(SPOTIFY_LIVE_KEY.TOP_TRACKS_THIS_YEAR);
```

`this_year` maps to Spotify’s `medium_term` affinity (~last 6 months), not a calendar year.

## Forms

Forms are **site-scoped** for public delivery (not env-pinned). Load the definition, render fields, then POST submissions:

```ts
import { createFormSubmissionTimer } from "@velafa/cms-sdk";

const form = await cms.getForm("form_…");
const timer = createFormSubmissionTimer();
await cms.submitForm(form.id, { email: "a@b.c", [form.honeypotFieldKey]: "" }, {
  ...timer,
  sourceUrl: "https://www.example.com/contact",
});
```

Public `Form` omits notification settings. Include `honeypotFieldKey` as an empty hidden field. Pass `startedAt` from `createFormSubmissionTimer()` so the API can reject bots that submit too quickly.

## Media

There is **no** public media list/get API. Media URLs (CloudFront / CDN) are embedded inside page sections, entry fields, and data feed `data`. Render those URLs as-is.

## Layout presets

The API seeds templates with these `layoutPreset` values (string constants also exported as `LAYOUT_PRESET`):

| Value | Typical use |
|-------|-------------|
| `content-page` | Generic content page |
| `listing` | Collection / index listing |
| `blog-article` | Blog post detail |
| `docs-article` | Docs article detail |
| `landing` | Landing / marketing page |

The SDK does **not** ship React components for these presets. Your site maps each preset to its own components.
