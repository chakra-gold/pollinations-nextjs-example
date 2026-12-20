# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no tags or releases, so entries are grouped by date.

## [Unreleased]

## [2024-09-15]

### Added
- Chat-based image generator on the home page: `usePollinationsChat` with a system prompt that turns the user's text
  into image parameters (JSON with prompt, seed, width, height and model), rendered with `PollinationsImage`.
- Favicons, Apple touch icon and Open Graph images; `pnpm-lock.yaml`.

### Changed
- `package.json` renamed to `karma-pollinations` (version `0.1337`, `"private": false`), with a description and `react-icons`.

## [2024-09-14]

### Added
- Next.js 14 project with `@pollinations/react`: a haiku with `usePollinationsText` and a lotus flower with
  `usePollinationsImage`.
- `PollinationsMarkdown` examples: a poem, then a markdown answer that embeds a generated image.

### Changed
- `@ts-expect-error` on the Pollinations import until the package ships its type definitions.
