# Changelog

All notable changes to this project will be documented in this file.

## [3.0.0] - 2027-01-01

### Features

- **build**: Deploy the documentation site to Azure Static Web Apps on pushes to `main`
- **css**: Add reusable spacing, colour, and grid utilities for migrated site styles
- **css**: Scope pagination layout classes to the pagination component
- **css**: Centre standalone images inside article content
- **docs**: Add Cloudflare Web Analytics to the documentation site
- **docs**: Refresh code guidelines for the reusable CSS library

### Bug Fixes

- **build**: Simplify the documentation build output for Azure Static Web Apps
- **build**: Update dependencies to resolve all 38 npm audit findings
- **css**: Keep half-width grid items aligned when content heights differ
- **test**: Fix repeated sections in Backstop screenshots, reduce Docker memory use, and refresh all 120 reference screenshots

### Migration

- Site-specific selectors have been removed from the library entrypoint where possible.
- Replace `g-paging` with `c-pagination-pages` and `g-paging-more` with `c-pagination-more`. The `c-pagination-more` class now styles the wrapper. Use `c-pagination-moreLink` on the link inside it.
- Apply `c-articleContent` to the article body to retain the typography, link styles, and paragraph spacing previously applied to all `article` elements.
- Replace `profile-desc` with `p-t--full p-b--full textNobel` and `metaData` with `p-t--2`.
- Replace repeated `g-article` wrappers with the `gridHalf` utility.
- Blog landing snapshot layout styles now live in the docs snapshot Sass and are no longer part of the library CSS.

## [2.1.0] - 2026-07-03

### Features

- **docs**: Polish the style guide shell layout, navigation, and preview presentation
- **docs**: Replace the menu logo with a brand lockup
- **docs**: Scope library styles to component and page previews
- **docs**: Reframe page snapshots as site examples
- **docs**: Standardise base, utility, component, and page documentation

### Bug Fixes

- **docs**: Improve style guide shell accessibility
- **docs**: Refine preview code boxes
- **docs**: Cool the style guide shell neutrals
- **test**: Modernise Backstop visual regression configuration
- **test**: Refresh and stabilise Backstop reference screenshots

### Migration

- The docs shell now uses its own `sg-` styles more consistently.
- Library CSS is scoped to rendered previews, reducing accidental coupling between the docs interface and the blog styles.

## [2.0.0] - 2026-06-27

### Features

- **build**: (breaking) Replace Grunt with npm scripts and Node.js helper scripts
- **build**: (breaking) Require Node.js 24 and npm 11
- **build**: Add GitHub Actions checks for pushes and pull requests
- **build**: Add verification scripts for CSS, documentation, and npm audit checks
- **css**: Migrate Sass imports to the module system with `@use`
- **css**: Replace deprecated Sass functions and division syntax
- **docs**: Add changelog for release notes

### Bug Fixes

- **build**: Resolve all reported npm audit vulnerabilities
- **build**: Stop tracking generated CSS assets
- **build**: Preserve existing generated CSS output during Sass migration
- **ci**: Update GitHub Actions versions to avoid Node.js 20 deprecation warnings

### Migration

- This version updates the project build tooling but does not intentionally change the generated production CSS.
- Use Node.js 24 and npm 11 when working on the project.
- Replace any direct Grunt commands with npm scripts:
  - `npm run build` builds the production CSS.
  - `npm run docs:build` builds and zips the documentation site.
  - `npm run check` runs the same verification used in CI.
