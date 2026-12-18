# Changelog

## 22.1.7 - 2026-12-18

- Development and build dependencies moved to fixed releases: `css-what` 8.1.0 (CVE-2026-141401), `glob` 14.0.9 (CVE-2026-144291), `vite` 8.4.4 (CVE-2026-140097).
- Browser tests run on `@stackline/karma` 2.0.0 instead of upstream `karma` 6.4.4, whose `glob` 7 dependency has no fixed release (CVE-2026-144291).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 16).

## 22.1.6 - 2026-11-05

- Update the runtime and current Angular 22 documentation to the published `@stackline/tslib@1.1.0`, based on upstream tslib 2.9.1.
- Preserve Angular 22 peer compatibility and historical documentation lines.

## 22.1.5 - 2026-11-04

- Refresh the current framework and compatible build/test dependencies.
- Validate normal installs, updates, and the maintained documentation with zero known npm audit vulnerabilities.
- Synchronize the current package documentation and release metadata.


All notable changes to this project will be documented in this file.

## 22.1.2 - 2026-09-28

- Adopt verified Stackline forks for stale direct runtime and test dependencies.
- Test aliased Karma and tslib with explicit peer resolution and the real Angular browser suites.
- Refresh the build/docs lockfiles to fix the ip-address development advisory.

## Unreleased

## 22.1.1 - 2026-09-28

- Organize package documentation, preserve examples and compatibility guidance, and add verified Stackline community links.
- Add precise Stackline discovery metadata and standardize GitHub release tooling on Node 24.20.0 and npm 11.19.0.
- Fail closed on registry lookup errors and use the reviewed GitHub artifact workflow for public npm releases.
- Build the maintained documentation against the local candidate package before publication.
- Patch vulnerable development and documentation dependencies within their existing compatible ranges.
- Include the previously committed linear-time identifier normalization hardening without changing public APIs.


- Replaced identifier and skin edge-trimming expressions with a shared linear
  normalizer, added adversarial-input tests, and removed no-op docs rewrites.
- Classified the 24 superseded per-example Angular 21 StackBlitz projects as
  immutable compatibility fixtures and added lockfile-to-manifest validation.
  The unified Angular 21 playground remains the maintained runnable example.
- Added a reproducible lockfile and CI build/audit gate for the maintained
  Angular 22 documentation application.

- Moved exact-version dependency records to `package.fixture.json`, repaired
  their validators, and added an offline catalog contract to keep historical
  metadata out of active dependency alerts.
- Corrected framework pins contaminated by newer Angular dependencies in 146
  historical records.

## [22.1.0] - 2026-08-19

### Changed
- Updated the tested runtime to Angular 22.1.3 and the build toolchain to Angular CLI 22.1.5, `@angular/build`, and ng-packagr 22.1.1.
- Refreshed compatible RxJS, tslib, Zone.js, Sass, Less, Karma, and Jasmine dependencies without changing consumer peer ranges.
- Added reproducible `npm ci`, package-content, build, and browser-test checks to GitHub Actions.
- Replaced deprecated Webpack builders and dynamic browser bootstrap APIs in the development apps without changing the published Angular module API.

### Fixed
- Repaired the root lockfile so clean installs include Bootstrap's required Popper peer.
- Ignored `__proto__`, `prototype`, and `constructor` during settings and template-context merges.
- Applied `limitSelection` consistently in the renderless/headless state API.

## [21.1.0] - 2026-05-26

### Added
- Published the Angular 21.1.0 release line with ADA-compliant keyboard/ARIA accessibility support.
- Documented the accessibility support in the GitHub README, npm README, and Angular 21 docs.

### Fixed
- Improved keyboard handling for the clear-all control, dropdown arrow button, and lazy-loaded list navigation.
- Corrected selected-chip overflow counting and classic-theme arrow placement when the dropdown opens upward.

## [21.0.0] - 2026-05-24

### Added
- Published the Angular 21 release line as `@stackline/angular-multiselect-dropdown@21.0.0`.
- Added Angular 21.2.14 clean test coverage for the published npm package.
- Added Angular 21 functional documentation with the live row-by-row test matrix.
- Added Angular 21.2.9 through 21.2.14 release-family metadata to the documentation matrix.

### Changed
- Updated the public README standard for the Angular 21 release line.
- Set Angular 21 peer dependencies to `>=21.0.0 <22.0.0`.
- Added the npm dist-tag `angular-21` pointing to `21.0.0`.
- Built the Angular 21 package with Angular Package Format through `ng-packagr@21.2.3`.
- Updated click/touch/scroll listener typings for Angular 21 package builds.
- Used `moduleResolution: bundler` in the Angular 21 clean test app for Angular subpath exports.

## [20.0.0] - 2026-05-24

### Added
- Published the Angular 20 release line as `@stackline/angular-multiselect-dropdown@20.0.0`.
- Added Angular 20.3.21 clean test coverage for the published npm package.
- Added Angular 20 functional documentation with the live row-by-row test matrix.
- Added Angular 20.3.19, 20.3.20, and 20.3.21 release-family metadata to the documentation matrix.

### Changed
- Updated the public README standard for the Angular 20 release line.
- Set Angular 20 peer dependencies to `>=20.0.0 <21.0.0`.
- Added the npm dist-tag `angular-20` pointing to `20.0.0`.
- Built the Angular 20 package with Angular Package Format through `ng-packagr@20.3.2`.
- Kept explicit `standalone: false` metadata for Angular 20 NgModule compatibility.

## [19.0.0] - 2026-05-24

### Added
- Published the Angular 19 release line as `@stackline/angular-multiselect-dropdown@19.0.0`.
- Added Angular 19.2.22 clean test coverage for the published npm package.
- Added Angular 19 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 19 release line.
- Set Angular 19 peer dependencies to `>=19.0.0 <20.0.0`.
- Added the npm dist-tag `angular-19` pointing to `19.0.0`.
- Built the Angular 19 package with Angular Package Format through `ng-packagr@19.2.2`.
- Added explicit `standalone: false` metadata to the library declarations required by Angular 19 NgModule builds.

## [18.0.0] - 2026-05-24

### Added
- Published the Angular 18 release line as `@stackline/angular-multiselect-dropdown@18.0.0`.
- Added Angular 18.2.14 clean test coverage for the published npm package.
- Added Angular 18 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 18 release line.
- Set Angular 18 peer dependencies to `>=18.0.0 <19.0.0`.
- Added the npm dist-tag `angular-18` pointing to `18.0.0`.
- Built the Angular 18 package with Angular Package Format through `ng-packagr@18.2.1`.

## [17.0.0] - 2026-05-24

### Added
- Published the Angular 17 release line as `@stackline/angular-multiselect-dropdown@17.0.0`.
- Added Angular 17.3.12 clean test coverage for the published npm package.
- Added Angular 17 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 17 release line.
- Set Angular 17 peer dependencies to `>=17.0.0 <18.0.0`.
- Added the npm dist-tag `angular-17` pointing to `17.0.0`.
- Built the Angular 17 package with Angular Package Format through `ng-packagr@17.3.0`.
- Escaped literal `@stackline` in the Angular 17 live test template as `&#64;stackline`.

## [16.0.0] - 2026-05-24

### Added
- Published the Angular 16 release line as `@stackline/angular-multiselect-dropdown@16.0.0`.
- Added Angular 16.2.12 clean test coverage for the published npm package.
- Added Angular 16 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 16 release line.
- Set Angular 16 peer dependencies to `>=16.0.0 <17.0.0`.
- Added the npm dist-tag `angular-16` pointing to `16.0.0`.
- Built the Angular 16 package with Angular Package Format through `ng-packagr@16.2.3`.

## [15.0.0] - 2026-05-24

### Added
- Published the Angular 15 release line as `@stackline/angular-multiselect-dropdown@15.0.0`.
- Added Angular 15.2.10 clean test coverage for the published npm package.
- Added Angular 15 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 15 release line.
- Set Angular 15 peer dependencies to `>=15.0.0 <16.0.0`.
- Added the npm dist-tag `angular-15` pointing to `15.0.0`.
- Built the Angular 15 package with Angular Package Format through `ng-packagr@15.2.2`.

## [14.0.0] - 2026-05-24

### Added
- Published the Angular 14 release line as `@stackline/angular-multiselect-dropdown@14.0.0`.
- Added Angular 14.3.0 clean test coverage for the published npm package.
- Added Angular 14 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 14 release line.
- Set Angular 14 peer dependencies to `>=14.0.0 <15.0.0`.
- Added the npm dist-tag `angular-14` pointing to `14.0.0`.
- Built the Angular 14 package with Angular Package Format through `ng-packagr@14.2.2`.

## [13.0.0] - 2026-05-24

### Added
- Published the Angular 13 release line as `@stackline/angular-multiselect-dropdown@13.0.0`.
- Added Angular 13.4.0 clean test coverage for the published npm package.
- Added Angular 13 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 13 release line.
- Set Angular 13 peer dependencies to `>=13.0.0 <14.0.0`.
- Added the npm dist-tag `angular-13` pointing to `13.0.0`.
- Switched the Angular 13 package build to Angular Package Format with `ng-packagr`.

## [12.0.0] - 2026-05-24

### Added
- Published the Angular 12 release line as `@stackline/angular-multiselect-dropdown@12.0.0`.
- Added Angular 12.2.17 clean test coverage for the published npm package.
- Added Angular 12 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 12 release line.
- Set Angular 12 peer dependencies to `>=12.0.0 <13.0.0`.
- Added the npm dist-tag `angular-12` pointing to `12.0.0`.

## [11.0.0] - 2026-05-24

### Added
- Published the Angular 11 release line as `@stackline/angular-multiselect-dropdown@11.0.0`.
- Added Angular 11.2.14 clean test coverage for the published npm package.
- Added Angular 11 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 11 release line.
- Set Angular 11 peer dependencies to `>=11.0.0 <12.0.0`.
- Added the npm dist-tag `angular-11` pointing to `11.0.0`.

## [10.0.0] - 2026-05-24

### Added
- Published the Angular 10 release line as `@stackline/angular-multiselect-dropdown@10.0.0`.
- Added Angular 10.2.5 clean test coverage for the published npm package.
- Added Angular 10 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 10 release line.
- Set Angular 10 peer dependencies to `>=10.0.0 <11.0.0`.
- Added the npm dist-tag `angular-10` pointing to `10.0.0`.

## [9.0.0] - 2026-05-24

### Added
- Published the Angular 9 release line as `@stackline/angular-multiselect-dropdown@9.0.0`.
- Added Angular 9.1.13 clean test coverage for the published npm package.
- Added Angular 9 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 9 release line.
- Set Angular 9 peer dependencies to `>=9.0.0 <10.0.0`.
- Added the npm dist-tag `angular-9` pointing to `9.0.0`.
- Added the Angular 9 live test loader mapping for `tslib`.

## [8.0.0] - 2026-05-24

### Added
- Published the Angular 8 release line as `@stackline/angular-multiselect-dropdown@8.0.0`.
- Added Angular 8.2.14 clean test coverage for the published npm package.
- Added Angular 8 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 8 release line.
- Set Angular 8 peer dependencies to `>=8.0.0 <9.0.0`.
- Added the npm dist-tag `angular-8` pointing to `8.0.0`.
- Added Angular 8-compatible `static: false` query metadata for `ContentChild` and `ViewChild`.

## [7.0.0] - 2026-05-24

### Added
- Published the Angular 7 release line as `@stackline/angular-multiselect-dropdown@7.0.0`.
- Added Angular 7.2.16 clean test coverage for the published npm package.
- Added Angular 7 functional documentation with the live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 7 release line.
- Set Angular 7 peer dependencies to `>=7.0.0 <8.0.0`.
- Added the npm dist-tag `angular-7` pointing to `7.0.0`.

## [6.0.0] - 2026-05-24

### Added
- Published the Angular 6 release line as `@stackline/angular-multiselect-dropdown@6.0.0`.
- Added Angular 6.1.10 clean test coverage for the published npm package.
- Added Angular 6 functional documentation with the same live row-by-row test matrix.

### Changed
- Updated the public README standard for the Angular 6 release line.
- Set Angular 6 peer dependencies to `>=6.0.0 <7.0.0`.
- Added the npm dist-tag `angular-6` pointing to `6.0.0`.
- Updated the Angular 6 live test loader for RxJS 6 `rxjs/operators`.

## [5.0.0] - 2026-05-24

### Added
- Published the Angular 5 release line as `@stackline/angular-multiselect-dropdown@5.0.0`.
- Added Angular 5.2.11 clean test coverage for the published npm package.
- Added Angular 5 functional documentation with the live row-by-row test matrix and generated HTML/TS/JSON examples.

### Changed
- Updated the public README standard for the Angular 5 release line.
- Set Angular 5 peer dependencies to `>=5.0.0 <6.0.0`.
- Added the npm dist-tag `angular-5` pointing to `5.0.0`.

## [2.0.5] - 2026-05-24

### Changed
- Standardized Angular 2 docs, live examples, and README usage on the primary `<angular-multiselect>` selector.
- Documented `<angular2-multiselect>` as a legacy compatibility alias only for applications migrating from the old outdated plugin.
- Updated the Angular 2 package metadata and documentation matrix to the tested `2.0.5` release.

## [2.0.4] - 2026-05-23

### Changed
- Updated the npm README to the maintained Stackline documentation standard.
- Updated the package homepage to `https://alexandro.net/docs/angular/multiselect/`.
- Added the short documentation URL for the Angular multiselect docs.

## [2.0.3] - 2026-05-23

### Added
- Documented the Angular 2 release as compatible with Angular 2.x and tested on Angular 2.4.10.
- Added the `theme` option for `classic` and `material` skins in the Angular 2 package.

### Changed
- Published only the tested Angular 2 package version, `@stackline/angular-multiselect-dropdown@2.0.3`.
- Locked Angular peer dependencies for the package to `>=2.0.0 <3.0.0`.

### Fixed
- Removed the high `z-index` from selected item remove icons.
- Centered the overflow counter beside selected items.

## [13.0.4] - 2026-04-03

### Added
- Added a direct "Test Live on StackBlitz" link to the project READMEs

### Changed
- Updated maintainer credits in the documentation to point to Alexandro Paixao Marques
- Removed deprecated Sass `@import` usage from the demo styles
- Moved Bootstrap CSS loading to the Angular styles pipeline

### Fixed
- Removed Angular Sass deprecation warnings from the demo build

### See Also
- [GitHub Repository](https://github.com/alexandroit/angular-multiselect-dropdown)
- [NPM Package](https://www.npmjs.com/package/@stackline/angular-multiselect-dropdown)

## [13.0.3] - 2026-04-03

### Added
- Full support for **Angular 21**
- New English README and npm presentation for the Angular 21 release line
- New badges for npm version, total downloads, monthly downloads, license, Angular 21, TypeScript, and GitHub stars

### Changed
- Updated Angular packages to `21.2.7`
- Updated `@angular/cli` and `@angular-devkit/build-angular` to `21.2.6`
- Updated `ng-packagr` to `21.2.2`
- Updated `@angular/cdk` to `21.2.5`
- Updated `@ng-bootstrap/ng-bootstrap` to `20.0.0`
- Updated TypeScript to `~5.9.3`
- Updated `zone.js` to `~0.16.1` for test compatibility
- Corrected the GitHub Pages base href to `/angular-multiselect-dropdown/`
- Tightened library peer dependencies to Angular 21

### Fixed
- Updated pointer, touch, scroll, and Escape event typings for Angular 21 builds
- Removed the ZoneJS runtime import from the demo app polyfills because Angular 21 is zoneless by default
- Updated test imports to use the current `zone.js` entry points
- Replaced outdated or broken README links with working GitHub and demo URLs

### How to Upgrade
```bash
npm install @stackline/angular-multiselect-dropdown@^13.0.3
```

### See Also
- [Angular Version Compatibility](https://angular.dev/reference/versions)
- [Angular Zoneless Guide](https://angular.dev/guide/zoneless)
- [GitHub Repository](https://github.com/alexandroit/angular-multiselect-dropdown)
- [NPM Package](https://www.npmjs.com/package/@stackline/angular-multiselect-dropdown)

## [12.0.1] - 2026-04-03

### Added
- New English README content tailored for the Angular 20 release line
- Stronger npm keywords and package metadata for easier discovery
- Clean publishing links for documentation, demo, repository, and issue tracking

### Changed
- Refined the Angular 20 package presentation for npm and GitHub
- Updated package links to the active repository at `alexandroit/angular-multiselect-dropdown`
- Standardized the release messaging around the `12.0.1` Angular 20 line

### Fixed
- Removed broken or outdated README links before publishing

### See Also
- [GitHub Repository](https://github.com/alexandroit/angular-multiselect-dropdown)
- [NPM Package](https://www.npmjs.com/package/@stackline/angular-multiselect-dropdown)

## [12.0.0] - 2026-04-03

### Added
- Full support for **Angular 20**
- Updated Angular 20 documentation and examples in English
- Refreshed demo build output for the GitHub Pages site

### Changed
- Updated all Angular dependencies to the latest Angular 20 releases
- Upgraded the Angular toolchain to `@angular/cli 20.3.22`
- Upgraded `ng-packagr` to `20.3.2`
- Upgraded TypeScript to `~5.8.0`
- Updated package metadata for the Angular 20 release line

### Fixed
- Fixed the virtual scroll `document.scrollingElement` typing issue for Angular 20 builds
- Regenerated `package-lock.json` from a clean Angular 20 install

### How to Upgrade
```bash
npm install @stackline/angular-multiselect-dropdown@^12.0.0
```

### See Also
- [GitHub Repository](https://github.com/alexandroit/angular-multiselect-dropdown)
- [NPM Package](https://www.npmjs.com/package/@stackline/angular-multiselect-dropdown)

## [11.0.0] - 2026-04-01

### Added
- Full support for **Angular 19**
- Complete TypeScript strict mode support  
- Enhanced Reactive Forms support
- Improved accessibility features
- New examples and documentation

### Changed
- Updated all Angular dependencies to 19.x
- Refactored component internals for better performance
- Improved theme system with SCSS enhancements
- Updated package structure for scoped npm publishing

### Fixed
- Fixed TypeScript compilation warnings
- Improved change detection strategy
- Better handling of large datasets with lazy loading

### Breaking Changes
- Requires Node.js 18+ and npm 9+
- Package name changed from `angular2-multiselect-dropdown` to `@stackline/angular-multiselect-dropdown`

### How to Upgrade
```bash
npm uninstall angular2-multiselect-dropdown
npm install @stackline/angular-multiselect-dropdown@^11.0.0
```

Update your imports:
```typescript
// Before
import { AngularMultiSelectModule } from 'angular2-multiselect-dropdown';

// After
import { AngularMultiSelectModule } from '@stackline/angular-multiselect-dropdown';
```

### Credits
- **Original Author**: Pradeep Terli ([CuppaLabs](https://github.com/CuppaLabs/angular2-multiselect-dropdown))
- **Current Maintainer**: Alexandro Paixao Marques ([Stackline](https://github.com/alexandroit))

### See Also
- [GitHub Repository](https://github.com/alexandroit/angular-multiselect-dropdown)
- [NPM Package](https://www.npmjs.com/package/@stackline/angular-multiselect-dropdown)
