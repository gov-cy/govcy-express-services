# Changelog
 
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.14.5] - 2026-12-09
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
  - **Impact:** npm package consumers **are affected**.

### Changed
- Updated `withinDaysBeforeToday` and `withinDaysAfterToday` to enforce only their respective inclusive date boundaries, allowing both rules to define a date window around today.

## [v1.14.4] - 2026-11-03
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
  - **Impact:** npm package consumers **are affected**.
- Updated vulnerable development dependency resolutions for `glob` and `minimatch`.
  - **Impact:** npm package consumers **are not affected**.

### Changed
- Updated `@gov-cy/govcy-frontend-renderer`
- Updated `@gov-cy/dsf-email-templates`
- Updated `express` to `4.22.3`
- Updated `multer` to `2.5.0`
- Updated `puppeteer` to `25.16.0`

## [v1.14.3] - 2026-10-16
### Fixed
- Fixed pages restored from the browser back/forward cache (bfcache) showing a disabled submit button. The page now shows the loading spinner and reloads when restored from bfcache.

## [v1.14.2] - 2026-10-16
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.
- Updated vulnerable **development dependencies** (`devDependencies`).
- **Impact:** npm package consumers **are not affected**.

### Changed
- Updated `@gov-cy/govcy-frontend-renderer`
- Updated `@gov-cy/dsf-email-templates`
- Replaced `nodemon` with Node's built-in `node --watch` for `npm run dev`
- Removed unused `patch-package` dev dependency

## [v1.14.1] - 2026-09-24
### Added
- Added Update My Details eligibility for foreign residents with ARC identifiers beginning with `05`.

## [v1.13.6] - 2026-09-17
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

### Changed
- Updated `@gov-cy/govcy-frontend-renderer`
- Updated `@gov-cy/dsf-email-templates`

## [v1.13.5] - 2026-09-03
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.13.4] - 2026-08-06
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.13.3] - 2026-07-06
### Changed
- Correction `two-third` layout should be `two-thirds`. This is the default layout so `two-third` falls back to the default layout.

## [v1.13.2] - 2026-07-06
### Changed
- Minor content changes

## [v1.13.1] - 2026-06-29
### Changed
- `homeRedirectPage` functionality now will only work on Production Environment.

## [v1.13.0] - 2026-06-24
### Added
- Support for `site.matomo.userId` only for authenticated users.

## [v1.12.3] - 2026-06-18
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.12.2] - 2026-06-17
### Changed
- Updated `@gov-cy/govcy-frontend-renderer`

### Removed
- Removed `mochawesome` dependency

### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.12.1] - 2026-06-03
### Changed
- Updated readme with menu navigation functionality

## [v1.12.0] - 2026-05-29
### Added
- Added new date validation checks:
  - `withinDaysBeforeToday` to require a date to be within the last N days (`today - N` to `today`).
  - `withinDaysAfterToday` to require a date to be within the next N days (`today` to `today + N`).
- Both checks reuse shared date parsing and support both date input styles accepted by the validator (`YYYY-M-D`/`YYYY-MM-DD` and `D/M/YYYY`).

## [v1.11.4] - 2026-05-27
### Changed
- Updated `@gov-cy/govcy-frontend-renderer`

### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.11.3] - 2026-05-21
### Added
- Added canonical validation rule names `textWide_EL_Latin` and `textWide_EL_Latin_TR`.

### Changed
- Kept `textWide_EL_Latn` and `textWide_EL_Latn_TR` as backward-compatible aliases of the canonical `Latin` rule names.
- Updated README validation docs to prefer `Latin` names and mark `Latn` names as deprecated aliases.

### Security
- Updated vulnerable **development-only dependencies** (`devDependencies`).
- No production/runtime dependency changes.
- **Impact:** npm package consumers are **not affected**.

## [v1.11.2] - 2026-05-12
### Changed
- Fixed vulnerabilities
- Added custom pages test starter with `allFeaturesRoutes.mjs` and `allFeaturesStarter.mjs`

## [v1.11.1] - 2026-05-05
### Changed
- Fixed vulnerabilities 

## [v1.11.0] - 2026-04-28
### Added
- Navigation menu on the header capabilities with `site.navigation`
  - Optional hidden mobile menu label support with `site.menuHideLabelVisibility`

## [v1.10.1] - 2026-04-20
### Changed
- Fixed view and delete urls issue with files in conditional radios, inside multiple things page.

## [v1.10.0] - 2026-04-20
### Changed
- Support eIDAS authentication
- CY Login callback now backfills missing `unique_identifier`, `profile_type`, and `legal_unique_identifier` from verified ID token claims when not returned by `/userinfo`, without overriding non-empty `/userinfo` values.
- Added `eidasNaturalPerson` CY Login policy for eIDAS natural-person identifier structure checks (`CC/CC/<identifier>`).
- CY Login policy middleware now stores the matched policy in `req.session.user.policy` and clears stale policy values before each policy evaluation.
- Added `user.policy` access in dataLayer when calculating conditional logic
- Added test in `conditionals.test.mjs` for CY Login `user.policy` and `user.profile_type`
- Vulnerabilities fixed

## [v1.9.4] - 2026-04-12
### Changed
- Fixed vulnerabilities

## [v1.9.3] - 2026-03-30
### Changed
- Fixed vulnerabilities

## [v1.9.2] - 2026-03-28
### Changed
- Updated `task-list` on `multiple things pages` to use the `page.multipleThings?.listPage?.title || page.pageData.title` instead of the `page.pageData.title`

## [v1.9.1] - 2026-03-27
### Changed
- Fixed vulnerabilities
- Updated `@govcy/govcy-frontend-renderer` and `@gov-cy/dsf-email-templates` to latest versions
- Added `user.profile_type` access in dataLayer when calculating conditional logic

## [v1.9.0] - 2026-03-26
### Added
- Introduced [task-list page](README.md#task-list-pages) support (GET middleware, resources, sample config, and tests) to surface task progress summaries.

## [v1.8.3] - 2026-03-16
### Changed
- Update backend integration documentation

## [v1.8.2] - 2026-03-15
### Changed
- Fixed vulnerabilities
- Update backend integration documentation

## [v1.8.1] - 2026-03-13
### Added
- Added [backend integration documentation](docs/Backend-integration-specification.md) for for systems that integrate with Express Services. 

## [v1.8.0] - 2026-03-07
### Removed
- Removed unused `/success/pdf` route
- Removed `Puppeteer` dependency

## [v1.7.6] - 2026-03-05
### Changed
- Fixed vulnerabilities

## [v1.7.5] - 2026-03-03
### Changed
- Fixed vulnerabilities

## [v1.7.4] - 2026-03-02
### Changed
- Fixed vulnerabilities

## [v1.7.3] - 2026-02-19
### Changed
- Fixed vulnerabilities

## [v1.7.2] - 2026-02-19
### Changed
- Fixed vulnerabilities

## [v1.7.1] - 2026-02-18
### Changed
- Fixed vulnerabilities
- Updated `Update My Details` page to support users 16+

## [v1.7.0] - 2026-01-12
### Added
- Ability to add multiple conditional radios in one page

## [v1.6.13] - 2026-01-08
### Changed
- Fixed vulnerabilities

## [v1.6.12] - 2026-01-08
### Changed
- Fixed vulnerabilities

## [v1.6.11] - 2025-12-22
### Changed
- Updated readme

## [v1.6.10] - 2025-12-22
### Changed
- Updated readme

## [v1.6.9] - 2025-12-03
### Changed
- Fixed vulnerabilities

## [v1.6.8] - 2025-12-03
### Changed
- Updated generic error messages

## [v1.6.7] - 2025-11-21
### Added
- New validation rule `valid` `textWide_EL`, `textWide_EL_Latn`, `textWide_EL_Latn_TR`, `textWide_UTF` intended for text inputs that accept a wider range of inputs.

## [v1.6.6] - 2025-11-21
### Changed
- Fixed issue on `govcyRoutePageHandler` when cookie service is not found

## [v1.6.5] - 2025-11-20
### Changed
- Fixed validation issue on `Update My Details` in review page

## [v1.6.4] - 2025-11-17
### Changed
- Fixed vulnerabilities

## [v1.6.3] - 2025-11-17
### Added
- New validation rule `valid` `nameCY` accepting Greek, English and Turkish characters

### Changed
- Fixed validation issue on `Update My Details` not accepting Turkish characters
- Updated the `valid` `name` validation to accept UTF-8 characters
- When `site.usesDSFSubmissionPlatform == true` the `cylogin_unique_identifier` is added to the submission data in the first position.

## [v1.6.2] - 2025-11-10
### Changed
- Fixed the issue of conditional radio storing values saved before

## [v1.6.1] - 2025-11-07
### Changed
- Updated readme with `site.usesDSFSubmissionPlatform` in sample service config JSON

## [v1.6.0] - 2025-11-03
### Added
- `site.usesDSFSubmissionPlatform` that indicates whether the service uses the DSF submission platform (transforms submission data as needed)
  - when `site.usesDSFSubmissionPlatform == true` the structure of an empty object is added on empty arrays in submission data.
- New validation rule `noSpecialCharsEl`

### Changed
- Updated email template for better readability

## [v1.5.0] - 2025-10-30
### Added
- [cyLogin Access Policies feature](README.md#cylogin-access-policies) with `"cyLoginPolicies": ["naturalPerson","legalPerson"]`
  - Natural persons (`naturalPerson`) cyLogin user policy
  - Legal persons (`legalPerson`) cyLogin user policy

### Changed
- Fixed bug on `/:siteId` for `Update my details` or `Multiple things page` 

## [v1.4.3] - 2025-10-29
### Changed
- Fixed spelling mistakes

## [v1.4.2] - 2025-10-29
### Changed
- Fixed spelling mistakes

## [v1.4.1] - 2025-10-28
### Changed
- Fixed vulnerabilities

## [v1.4.0] - 2025-10-27
### Added
- [Custom pages](docs/Custom-pages.md) and custom logic feature

## [v1.3.1] - 2025-10-23
### Changed
- Updated NPM publishing

## [v1.3.0] - 2025-10-22
### Added
**New features**:
- [Multiple things feature](README.md#multiple-things-pages-repeating-group-of-inputs)
- [Update my details pages](README.md#update-my-details-pages)

### Changed
- Styles for express services
- Fixed vulnerabilities

## [v1.2.0] - 2025-09-19
### Added
- `site.reviewPageHeader` , `site.successPageHeader` and `site.successEmailHeader` to be used for the `review` and `success` pages and `email`. 

## [v1.1.1] - 2025-09-17
### Added
- Added more unit tests

### Changed
- Updated `NOTES.md`documentation 
- Updated `express-service-shema.json`

## [v1.1.0] - 2025-09-16
### Added
- Added more unit tests 

## [v1.0.0] - 2025-09-15 
### ⚠️ Breaking Changes
- the `submission` data send via the API:
  - Changed to use **camelCase** instead of snake_case, to be aligned with the DSF submission platform. Here is how the data looks like:
```json
{
  "submissionUsername" : "",   // User's username
  "submissionEmail" : "",      // User's email
  "submissionData": "{}",      // Raw data as submitted by the user in each page
  "submissionDataVersion": "", // The submission data version
  "printFriendlyData": "[]",   // Print friendly data
  "rendererData" :"{}",        // Renderer data of the summary list
  "rendererVersion": "",       // The renderer version
  "designSystemsVersion": "",  // The design systems version
  "service": "{}"               // Service info
}
```
  - `submissionData` no longer has the `formData` part of the `pageUrl.formData.elementName`. It directly uses `pageUrl.elementName` for example:
```json
{
  "index": {
    "certificate_select": [
      "birth",
      "permanent_residence"
    ]
  },
  "data-entry-radios": {
    "mobile_select": "mobile",
    "mobileTxt": ""
  },
  "data-entry-textinput": {
    "mobile": "+35722404383",
    "dateGot": "1212-01-12",
    "appointment": "03/09/2025"
  },
  "data-entry-all": {
    "txtMobile": "",
    "txtName": "",
    "txtEmail": "",
    "txtNumeric": "",
    "dateInput": "",
    "datePicker": "",
    "checkboxes": [],
    "radios": "",
    "textArea": "",
    "textArea1": "",
    "textArea2": "",
    "select1": "",
    "file1Attachment": {
      "sha256": "mock-sha256-hash",
      "fileId": "mock-file-id"
    }
  },
  "radios-conditions": {
    "id_select": "",
    "id_number": "",
    "id_country": "",
    "arc_number": "",
    "passport_number": "",
    "passport_country": ""
  }
}
```
- `checkboxes` values are normalized to **arrays** (including `[]` when no options are selected).

### Added
- **Temporary save & load feature** for service submissions. See more on the [temporary save feature in README.md](./README.md#-temporary-save-feature).
- **File upload feature** for service submissions. See more on the [files uploads feature in README.md](./README.md#%EF%B8%8F-files-uploads-feature).

### Changed
- Updated `govcy-frontend-renderer` for
  - better screen reader support on the `summaryList` which is used in the `review` and `success` page
  - `warning` component support
  - `header title with links` support. To do that the `site.headerTitle` must look something like this:
```json
{
    "site" : {
        ...
        "headerTitle" : 
        {
            "title": {
                "en":"Header title", 
                "el":"Τιτλός επικεφαλιδας"
            },
            "href": {
                "en":"/service-id",
                "el":"/service-id"
            }
        },
        ...
    }
}
```
- `Header title link - Backward compatibility`: If `site.headerTitle.title` is not set, the `site.headerTitle` will be used instead, as was before v1.x.x , for example:
```json
{
    "site" : {
        ...
        "headerTitle" : 
        {
            "en":"Header title", 
            "el":"Τιτλός επικεφαλιδας"
        }
        ...
    }
}
```

### Security
- Updated to handle [Axios is vulnerable to DoS attack through lack of data size check](https://github.com/advisories/GHSA-4hjh-wcwx-xvwj) issue

## [v0.2.16] - 2025-08-06
### Added
- Workflow to publish legacy and dev versions `tag-and-publish-legacy-and-dev.yml`
- Release noted document `RELEASE.md`

## [v0.2.14] - 2025-08-04
### Added
- Footer icons support with `site.footerIcons`

## [v0.2.13] - 2025-08-03 - Stable Submission Data Schema
### Changed
- Implemented **template-driven** `submissionData` generation inside `prepareSubmissionData()`:
  - Now builds a complete, schema-consistent `submission_data` object based on the service config (JSON definition).
  - Each `pageUrl` includes all expected fields under a `formData` object, even if not filled or shown to the user.
  - Nested `conditionalElements` (e.g. inside `radios.items[]`) are always included, regardless of user selection.

## Why it matters
- Guarantees a **stable, predictable submission schema** for API consumers (e.g., Excel exports, backoffice integrations).
- Eliminates variation caused by hidden/skipped inputs or conditionally rendered pages.

## [v0.2.12] - 2025-07-29
### Changed
- Added ability to load non secret environmental variables from version controlled files with `.env.development`, `.env.staging`, and `.env.production`
- Moved Matomo configuration to `.env.development`, `.env.staging`, and `.env.production`
- Updated documentation

## [v0.2.11] - 2025-07-29
### Changed
- Ability to show new lines on summary list items

## [v0.2.10] - 2025-07-26
### Changed
- All pages now include `isTesting` on staging.

## [v0.2.9] - 2025-07-25
### Changed
- Updated resources
- In the success page instead of `/${siteId}/success/pdf` the href is `javascript:window.print()`

## [v0.2.8] - 2025-07-24
### Changed
- Updated security and cache control headers middleware.

## [v0.2.7] - 2025-07-24
### Changed
- Cookie settings for `staging` and `production` environments.

## [v0.2.6] - 2025-07-24
### Changed
- The way the secrets are loaded. They are loaded from the `/secrets/.env` file now.

## [v0.2.5] - 2025-07-22
### Changed
- API requests now conditionally accept self-signed certificates if `ALLOW_SELF_SIGNED_CERTIFICATES=true` in `.env`.
- Updated `README.md` with information about environment variables.

## [v0.2.4] - 2025-07-22
### Changed
- Fixed critical vulnerabilities.

## [v0.2.3] - 2025-07-22
### Changed
- API requests now conditionally include the `dsfgtw-api-key` header only if the value is present in JSON config.

## [v0.2.2] - 2025-07-16
### Changed
- Updated `index.mjs` to start the server with HTTP on `staging` and `production` environments
- Updated `INSTALL-NOTES.md` for docker instructions

## [v0.2.1] - 2025-07-14
### Changed
- Updated `test.json` to include conditional logic
- Updated readme for conditional logic

## [v0.2.0] - 2025-07-13
### Added
- ✨ Page-level conditional logic via `pageData.conditions` array.
- Introduced `govcyExpressions.mjs` module to safely evaluate logic expressions using `new Function`.
- Page middlewares (`govcyPageHandler`, `govcyFormsPostHandler`) updated to evaluate conditions post-submission and apply redirects.
- Review post middleware (`govcyReviewPostHandler`) updated to evaluate conditions and ignore validation checks for pages that are conditionally-redirected.
- Conditional logic integrated into:
  - Review page generation
  - Submission data via `prepareSubmissionData` and `preparePrintFriendlyData`
  - Print and renderer data
- Skipped pages are excluded from submission, review summary, and validation.
- Unit tests added: `govcyExpressions.test.mjs`
- Functional tests added: `conditionals.test.mjs`

### Changed
- Updated `govcySubmitData.mjs` to skip conditionally-redirected pages from all derived output (submission, print, review).
- Improved error handling and logging during expression evaluation.
- Unit test `govcySubmitData.test.mjs` updated to match changes

### Notes
- Expressions must use safe accessors: e.g., `String(... || '')` or optional chaining.
- This is a major logic enhancement; ensure thorough testing before rollout.

## [v0.1.7] - 2025-06-26
### Added
- Support for expressions with `utils/govcyExpressions`

## [v0.1.6] - 2025-06-20
### Changed
- Support for multiple languages for `site.homeRedirectPage`

## [v0.1.5] - 2025-06-18
### Added
- Added best practices documentation

## [v0.1.4] - 2025-06-18
### Changed
- Updated readme

## [v0.1.3] - 2025-06-18
### Changed
- Replaced `submission_id` with `referenceValue` on the `submission.data` to align with the DSF submission platform

## [v0.1.2] - 2025-06-18
### Changed
- Readme with better documentation

## [v0.1.1] - 2025-06-17
### Added
- `tag-and-publish-on-version-change` workflow

## [v0.1.0] - 2025-06-16
### Added
- Initial release
