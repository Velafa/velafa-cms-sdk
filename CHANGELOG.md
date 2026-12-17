# Changelog

What changed in each version of `@velafa/cms-sdk`.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [semantic versioning](https://semver.org/). While the version starts with 0, a release can include changes you need to adapt to. Those are marked **Breaking**. Dates are when the version was published to npm, in UTC.

## [Unreleased]

This will be 0.2.0. It isn't on npm yet.

### Added

- `getForm` loads a form's public definition: its fields, success message and the name of its hidden spam-check field.
- `submitForm` sends a visitor's answers to a form.
- `createFormSubmissionTimer` records when someone starts filling in a form, so the API can spot bots that submit too fast.
- `FORM_FIELD_TYPE`, and types for forms and submissions.

## [0.1.3] - 2026-08-01

### Added

- `getSiteSettings` returns the favicons and default Open Graph image of the environment you read from.

## [0.1.2] - 2026-07-31

### Changed

- **Breaking:** "Live items" are now called "data feeds". To update, rename:
  - `getLiveItem` to `getDataFeed`
  - the `LiveItem` type to `DataFeed`
  - `ERROR_CODE.LIVE_ITEM_NOT_FOUND` to `ERROR_CODE.DATA_FEED_NOT_FOUND`

### Added

- A data feed includes `versionId`, the content version it came from.

## [0.1.1] - 2026-07-30

### Added

- `getLlmsFullTxt` and `getRobotsTxt` load the published `llms-full.txt` and `robots.txt`.
- `llmsFullTxtResponse` and `robotsTxtResponse` in `@velafa/cms-sdk/next` serve those files from your own Next.js site.

## [0.1.0] - 2026-07-30

The first version on npm.

### Added

- `createCmsClient`, a typed client for published content: `resolve` finds the page at a path, `listEntries` lists a collection, and `getLiveItem` loads a live item.
- `getSitemap` and `getLlmsTxt` load the published `sitemap.xml` and `llms.txt`.
- `CmsApiError`, and helpers to check for errors such as a page that doesn't exist.
- Helpers for the Next.js App Router in `@velafa/cms-sdk/next`: a client set up from environment variables, `resolvePage`, `buildMetadata`, and responses for `sitemap.xml` and `llms.txt`.

[Unreleased]: https://github.com/Velafa/velafa-cms-sdk/compare/a406d6878d3b68a2ff19a93b9443fd80902fe01b...main
[0.1.3]: https://www.npmjs.com/package/@velafa/cms-sdk/v/0.1.3
[0.1.2]: https://www.npmjs.com/package/@velafa/cms-sdk/v/0.1.2
[0.1.1]: https://www.npmjs.com/package/@velafa/cms-sdk/v/0.1.1
[0.1.0]: https://www.npmjs.com/package/@velafa/cms-sdk/v/0.1.0
