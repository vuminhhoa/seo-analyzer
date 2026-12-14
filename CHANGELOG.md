# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.3] - 2026-12-14

### Changed

- The package no longer ships source maps: 912 kB instead of 2.1 MB (4.4 MB unpacked instead of 11.9 MB). The build is Babel output close to the source, which is on GitHub; your bundler makes its own maps.

## [0.1.2] - 2026-12-14

The first release on npm with the 0.1.1 fixes: 0.1.1 was tagged but never reached npm. Same code as 0.1.1.

### Changed

- Releases are staged on npm by GitHub Actions (trusted publishing, with provenance) and go live once the maintainer approves them with 2FA.

## [0.1.1] - 2026-12-13

### Security

Upgrade if your app passes untrusted HTML or keywords to the analyzer.

- `helpers.calculateKeywordDensity` parses the HTML in an inert `DOMParser` document instead of the live page.
- Keywords and related keywords are escaped before being used in regular expressions. Keywords such as `c++` no longer break the meta title and meta description checks.
- Video counting stays fast on large or malformed HTML.

## [0.1.0] - 2026-10-25

The first public release as `@vuminhhoa/seo-analyzer`.

### Changed: SEO checklist review (October 2026)
Every check was reviewed against current Google Search Central guidance, with the current Yoast SEO defaults used where Google sets no number. The rationale and sources are in [docs/checklist.md](docs/checklist.md). **Scores change for most pages.**

- `keyphraseDensity`: 1–1.5% → **0.5–3%**. Under 0.5% is now `improve`, and over 3% (keyword stuffing) is `bad`. Priority high → medium.
- `metaDescriptionLength`: 150–160 → **120–160** characters.
- `textLength`: "600 words and 2,500 characters" → **300 words** (`improve` from 200). Priority high → medium. Google has no preferred word count.
- `titleWidth`: 50–70 characters → **400–600 px** when `titleWidth` is given, otherwise 40–60 characters. Too short is now `improve`.
- `singleH1`: a missing H1 or several H1s is now `improve`, not `bad`. Google says multiple H1s are fine. Priority high → medium.
- `externalLinks`: no external link is now `improve`. `nofollow` links count. Priority high → low. Outbound links are not a ranking factor.
- `numberTitle`: a title without a number is now `improve` (a suggestion), not `bad`. Priority high → low.
- `slugKeyword` (medium → low) and `urlLength` (high → low): Google says keywords in URLs have "hardly any effect".
- `metaDescriptionKeyword`, `images`, `textParagraphTooLong`, `textSentenceLength`, `relatedKeywords`: priority high → medium.
- `textParagraphTooLong`: added the `improve` band (151–200 words). It was unreachable before.
- `textSentenceLength`: now grades the **share** of long sentences (`improve` over 25%, `bad` over 30%) instead of comparing that share to the 20-word limit. Custom `content` messages are no longer overwritten.
- Most thresholds are now configurable through each assessment's `parameters`.
- `keyphrase` (focus keyword set) is still shown but **no longer scored**. It used to give 100 points just for typing a keyword. Added the `info` priority (weight 0) for this.
- `titleKeyword`: a keyword repeated in the title is now `improve`. Google treats repeated terms as spammy.
- `textImages`: alt text that repeats the keyword is now `improve`. Google warns against keyword-filled alt attributes.

### Added: new checks (October 2026 review)
- `linkText` (medium): flags generic or empty anchor text such as "click here" or "read more".
- `titleYear` (medium): flags a past year in the title, since Google may rewrite titles with obsolete dates.
- `imageFileNames` (low): flags generic image file names (`IMG_1234.jpg`, `image1.png`, hashes).
- `subheadingDistribution` (medium): flags sections over 300 words without a subheading.
- `productSchema` (high): checks the Product structured data passed as the new `productSchema` paper attribute against Google's required properties for merchant listings (`name`, `image`, `offers.price`, `priceCurrency`) and recommended ones (`brand`, GTIN, `sku`, `availability`, ratings).

### Removed
- `numberTitle`: Google has no guidance on numbers in titles, and the check encouraged clickbait titles.
- Unused, WordPress-only code that imported the undeclared `@wordpress/i18n`: `parsedPaper/assess/`, `scoring/renderers/AssessorPresenter.js` and `config/presenter.js`.
- The unused `loglevel` dependency and the Grunt and legacy ESLint tooling.

### Fixed
- `textLength` counted the gaps between words instead of the words ("one two three" counted as 2). It now uses the `wordCountInText` research, which also counts Japanese correctly.
- `schema` never set its score, and gave an empty status (`NaN` score) on pages that are not products, collections or blog posts. It now applies only to those pages.
- `urlLength` gave full points to pages without a URL. It now applies only when there is a slug.
- `textParagraphTooLong` threw on a text without paragraphs.
- `TextImagesAssessment#fix` built the fallback alt text as just the shop name, because of operator precedence. It now uses "shop | title" as intended.
- The overall score was `NaN` when no scored check applied. It is now 0.
- `SubheadingsKeyword` always failed because it read a property that does not exist (`match`).
- The overall score was `NaN` when `h1Count` was not passed. The H1 check now counts `h1Count` (H1s rendered outside the text, default 0) plus the `<h1>` tags in the text.
- `UrlLength` never set its score, so a short URL counted as 0 points. Overall scores go up for every page.
- The internal and external link checks were silently dropped in browser bundles without Node polyfills (Vite, for example). `url` and `events` are now dependencies.
- A broken import path in `parsedPaper/build/tree/metadata/buildTree.js`.

### Changed
- Connected the repository to upstream `yoastseo` history (fork point `d30b500`) and added a monthly upstream sync workflow.
- Restored 87 upstream files that differed only in formatting to their original form, and added a `yoastseo` import alias so they need no changes.
- Synced with upstream `yoastseo` up to `afe80002` (2026-10-13). Researches now work on the parsed HTML tree, and the stemmers and function word lists are updated. Farsi multi-word function words are now split.
- The `ParagraphTooLong`, `KeyphraseDensity` and `SubheadingsKeyword` assessments read the new research result shapes.
- Published as `@vuminhhoa/seo-analyzer`, with the internal import alias `@seo-analyzer`.
- `CombinedAssessor` runs the SEO and content assessors together.
- Translation keys use the `SeoAnalyzer.*` prefix.
- Renamed the related-keywords CSS classes to `SeoAnalyzer-RelatedKeywords__*`.
- The related-keywords research also reads `data.after_content`.
- The "Learn more" links point to [docs/checklist.md](docs/checklist.md).
- `react`, `react-dom` and `@shopify/polaris*` are now peer dependencies.

### Added
- `getResearcher( languageOrLocale )` in `languageProcessing/getResearcher`.
- `Paper#getProvidedImages()` and `Paper#hasProvidedImages()`. With the `providedImages` attribute, the image researches assess only the images you pass in.
- `yarn check:imports`, run as part of `yarn lint`, fails on imports that do not resolve.

### Development
- Added a playground (`yarn dev`): a Vite + Polaris app that runs the analysis from `src/` with hot reload and shows the raw research output.
- Added `.nvmrc`.
- Added a Vitest suite (`yarn test`) with regression snapshots, and run it in CI.
- `yarn check:imports` now also fails on undeclared packages and on Node built-ins without a browser polyfill.

[Unreleased]: https://github.com/vuminhhoa/seo-analyzer/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/vuminhhoa/seo-analyzer/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/vuminhhoa/seo-analyzer/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/vuminhhoa/seo-analyzer/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/vuminhhoa/seo-analyzer/releases/tag/v0.1.0
