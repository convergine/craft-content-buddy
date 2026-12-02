# Content Buddy - Changelog

All notable changes to this project will be documented in this file.

## 1.3.3 - 2026-12-02
### Fixed
- Language exclusions were not saved for drafts. [Issue #67](https://github.com/convergine/craft-content-buddy/issues/67)

## 1.3.2 - 2026-10-22
### Fixed
- Entries that don't exist on the primary site were not translated. [PR #65](https://github.com/convergine/craft-content-buddy/pull/65)
- Slugs were translated from the target site's slug instead of the source site's. [PR #66](https://github.com/convergine/craft-content-buddy/pull/66)
- Translating to all languages failed for entries and products that don't exist on, or are disabled on, the primary site.
- Disabled products and categories were not translated, and translating a disabled product failed with an error.

## 1.3.1 - 2026-10-14
### Added
- File search with OpenAI Vector Stores for GPT-5 models. [Issue #63](https://github.com/convergine/craft-content-buddy/issues/63)
- Text generation and translation with OpenAI GPT-5.6 models.
- Image generation with OpenAI GPT Image 2.5.

### Changed
- OpenAI now defaults to `gpt-5.6-terra` for text and `gpt-image-2.5-flare` for images. Models that OpenAI has shut down or shuts down on October 23, 2026, including `gpt-3.5-turbo`, DALL·E and `gpt-image-1`, have been removed, and any previously selected model is migrated to its replacement. [Issue #64](https://github.com/convergine/craft-content-buddy/issues/64)
- Translating with an OpenAI Assistant has been removed, as OpenAI shut down the Assistants API.

### Fixed
- Installing the plugin failed on MySQL servers that require primary keys (`sql_require_primary_key`).
- Responses from `gpt-4.1` and `gpt-4.1-mini` were cut off at 2,000 tokens.
- Incomplete GPT-5 responses could be saved as blank text.
- The OpenRouter settings on the Translation screen followed the text generation provider.

## 1.3.0 - 2026-07-10
### Added
- Anthropic (Claude) as a text generation and translation provider.
- OpenRouter as a text generation and image generation provider.
- Image generation with OpenAI GPT-5.
- Text generation and translation with OpenAI GPT-5 models.
- Import and export of plugin settings.
- Translating with a configured OpenAI Assistant.
- Support for translating Hyper fields. [PR #52](https://github.com/convergine/craft-content-buddy/pull/52)
- Support for translating SEOmatic fields. [PR #53](https://github.com/convergine/craft-content-buddy/pull/53)
- Support for translating Commerce product slugs. [PR #56](https://github.com/convergine/craft-content-buddy/pull/56)
- Translating links to assets (PDFs or images) during bulk translation.
- A cancelable `TranslateFieldEvent` for excluding fields from translation from your own module. [PR #55](https://github.com/convergine/craft-content-buddy/pull/55)
- A reasoning effort setting for Grok 4.3 translations.

### Changed
- Updated the available OpenAI and Grok models.
- Grok now defaults to `grok-4.3`. Models that xAI retired on May 15, 2026 have been removed, and any previously selected xAI model is migrated to `grok-4.3`.

### Fixed
- Translating a field could fail with a fatal "class not found" error.
- Translation stopped on entries whose field layout referenced a deleted field. [Issue #49](https://github.com/convergine/craft-content-buddy/issues/49)
- Image generation failed when saving to an external filesystem such as Amazon S3 or DigitalOcean Spaces. [Issue #58](https://github.com/convergine/craft-content-buddy/issues/58)
- Matrix field content could be lost during a full translation when the target-language entry did not yet exist. [Issue #61](https://github.com/convergine/craft-content-buddy/issues/61)
- Some fields could not be found for translation. [Issue #62](https://github.com/convergine/craft-content-buddy/issues/62)
- Disabled target elements were skipped when locating the element to translate. [PR #57](https://github.com/convergine/craft-content-buddy/pull/57)
- Slugs of disabled elements were not translated. [PR #60](https://github.com/convergine/craft-content-buddy/pull/60)
- Bulk translation only looked for elements on the primary site. [PR #59](https://github.com/convergine/craft-content-buddy/pull/59)
- The source site for a translation was not always taken from the current request. [PR #51](https://github.com/convergine/craft-content-buddy/pull/51)
- Translating with a GPT-5 model did not use the correct OpenAI endpoint, and could bypass a configured OpenAI Assistant.
- The selected translation model for Anthropic and OpenRouter was ignored, so translations used the content generation model.
- Translating SEOmatic fields could corrupt the Open Graph site-name position.
- The translation settings screen could error while loading OpenAI assistants.
- Translations could include extra commentary before the translated text.
- Submitting an email address under News & Updates did nothing.

## 1.2.11 - 2025-09-03
### Added
- Support for OpenAI assistant models in translations.

### Fixed
- Duplicate words appearing in translations.
- Disabled entries incorrectly saving as enabled after translation.
- Broken links when using `@` entry syntax.
- Cropped text in translations.
- Special characters breaking translated URLs.

## 1.2.10 - 2025-07-16
### Fixed
- Resolved an issue affecting the translation of `<img>` tags within CKEditor fields.
- Fixed translation issues with Gaelic languages when using OpenAI.

## 1.2.9 - 2025-06-17
### Fixed
- Resolved an issue where the bulk translation exclusions table was not created correctly on systems with `sql_require_primary_key` enabled.

## 1.2.8 - 2025-06-12
### Added
- Support for DeepL glossaries.
- Option to exclude entries from bulk translations.

## 1.2.7 - 2025-06-10
### Added
- Added support for translating [Craft Commerce](https://craftcms.com/commerce) products, including product variant fields. [Issue #40](https://github.com/convergine/craft-content-buddy/issues/40)

### Changed
- Adjusted enabled fields to store with UID instead of handle, fixing issues with Craft CMS 5.x multi-instance fields. [Issue #43](https://github.com/convergine/craft-content-buddy/issues/43)

### Fixed
- Include Content Buddy settings table to the install migration script. [Issue #47](https://github.com/convergine/craft-content-buddy/issues/47)

## 1.2.6 - 2025-05-28
### Added
- Added support for translating [SEO](https://plugins.craftcms.com/seo) metadata, including title, description, and keywords.

### Changed
- Allow selecting how many related entries to generate. [Issue #41](https://github.com/convergine/craft-content-buddy/issues/41)
- Moved settings storage to it's own database table to allow management of settings even when admin changes are disabled.
- Split content into chunks when translating large entries to avoid issues with large content translations being cut in half.

### Fixed
- Generated related entries now include slugs. [Issue #41](https://github.com/convergine/craft-content-buddy/issues/41)
- Fixed an issue with buddy button functionality when having multiple slide-out panels on the same page.

## 1.2.5 - 2025-04-10
### Added
- Added GPT-4.5 Preview to the available models for OpenAI.
- Added Grok 3 & 2 to the available models for x.AI.
- Allow generating entries related to the current entry's fields. [Issue #25](https://github.com/convergine/craft-content-buddy/issues/25)

### Changed
- Show a link to the translated pages in the translation overview.

### Fixed
- Buddy button not rendering on dynamically added CKEditor fields. [Issue #36](https://github.com/convergine/craft-content-buddy/issues/36)
- Issue with migrations not being applied after updates. [Issue #38](https://github.com/convergine/craft-content-buddy/issues/38)
- Save drafts before translating, and create matrix fields when translating entries that don't exist yet. [Issue #39](https://github.com/convergine/craft-content-buddy/issues/39)
- Issue with large content translations cut in half when using gpt-3.5-turbo and gpt-4-turbo models.
- Make sure MatrixBlock translations are only processed in Craft CMS 4.x.
- Issue with translations removing some HTML tags.

## 1.2.4 - 2025-03-19
### Changed
- Allow selecting different API versions for DeepL.

### Fixed
- Fixed an issue with translating nested entries in CKEditor fields.

## 1.2.3 - 2025-03-18
### Fixed
- Fixed an issue with DeepL Pro API keys.

## 1.2.2 - 2025-03-12
### Added
- Allow translating nested entries in CKEditor fields for CraftCMS 5.x.

## 1.2.1 - 2025-03-04
### Added
- Added the ability to translate Assets.

### Fixed
- Fixed an issue when translating Categories to all languages.

## 1.2.0 - 2025-02-21
### Added
- Added DeepL integration, available in text translation models.
- Added o1 and o3-mini to the available models for OpenAI.
- Added Stable Diffusion 3.5 models to the available list for image generation.
- Added the ability to translate Categories.

### Changed
- Separated the translation and generation settings into two separate tabs in the plugin settings.
- Allow the user to set delays for bulk translations.

### Fixed
- Fixed an issue with license notices displaying when they shouldn't.

## 1.1.14 - 2025-01-13
### Fixed
- Fixed an issue that prevented the Users and Assets sections from opening. [Issue #35](https://github.com/convergine/craft-content-buddy/issues/35)

## 1.1.13 - 2025-01-06
### Added
- Added an option to translate content to all languages at once.
- Allow translating of entry slugs. [Issue #28](https://github.com/convergine/craft-content-buddy/issues/28)

## 1.1.12 - 2024-12-09
### Changed
- Allow changing the order of the prompts in the Quick Menu. [Issue #32](https://github.com/convergine/craft-content-buddy/issues/32)
- Added an option to toggle the translation button in the Quick Menu. [Issue #33](https://github.com/convergine/craft-content-buddy/issues/33)

### Fixed
- Adjusted the max tokens limit for x.AI Grok to resolve usage issues.
- Resolved an issue where the title field from the Navigation plugin was not displaying the Quick Menu.
- Adjusted CK Editor field UI to display the Quick Menu properly. [Issue #34](https://github.com/convergine/craft-content-buddy/issues/34)
- Resolved an issue where translations could override the slug with the original site's slug.

## 1.1.11 - 2024-11-11
### Fixed
- Fixed error handling for x.AI processing.

## 1.1.10 - 2024-11-01
### Added
- Added x.AI Grok to the available models for text generation.

### Fixed
- Fixed a migration error related to project configurations.

## 1.1.9 - 2024-10-18
### Added
- Added support for DALL-E 3 and Stable Diffusion v3 engines in the Image Generation Settings.

### Changed
- Updated translation prompt parameters to support large-scale translations using the GPT-4o and GPT-4o-mini models, ensuring more efficient handling of complex multilingual content.

### Fixed
- Resolved and issue with keyboard shortcuts not working after running prompts. [Issue #30](https://github.com/convergine/craft-content-buddy/issues/30)
- Fixed a migration error related to project configurations.

## 1.1.8 - 2024-09-26
### Changed
- Removed choices for individual matrix field translation, allowing to toggle all matrix fields at once.

### Fixed
- Fixed an issue with modifying prompt instructions.

## 1.1.7 - 2024-09-09
### Fixed
- Hotfix for CraftCMS 4.x single-page and full-site translations.

## 1.1.6 - 2024-09-09
### Fixed
- Resolved issues with translation of multiple entry types and nested matrix fields in CraftCMS 5.x for both single-page and full-site translations.

## 1.1.5 - 2024-09-06
### Changed
- Exporting project configurations now utilizes config handles.
- Removed the word limit on prompt templates.

### Fixed
- Resolved matrix field translation issues in CraftCMS 5.x for both single-page and full-site translations. [Issue #27](https://github.com/convergine/craft-content-buddy/issues/27)

## 1.1.4 - 2024-08-28
### Added
- Added GPT-4o and GPT-4o mini to the selectable models in API settings.
- Added support for structures. [Issue #26](https://github.com/convergine/craft-content-buddy/issues/26)

### Fixed
- Resolved an issue where translating matrix fields would fail if those fields did not exist on the target site. Now, the error will no longer block the translation of other content. However, to ensure matrix fields are translated, you must modify the matrix field's "Propagation Method" on the source site. Change it to any option other than "Only save blocks to the site they are created in." This setting prevents fields from being copied to other languages, and since Content Buddy does not create fields, it cannot translate matrix fields that do not exist on the target site. [Issue #27](https://github.com/convergine/craft-content-buddy/issues/27)

## 1.1.3 - 2024-05-31
### Fixed
- Fixed issue with site translation on fresh install

## 1.1.2 - 2024-05-31
### Added
- Ability to translate single pages with a click [Issue #7](https://github.com/convergine/craft-content-buddy/issues/7)

## 1.1.1 - 2024-04-03
### Fixed
- Fixed issue with fresh installation [Issue #24](https://github.com/convergine/craft-content-buddy/issues/24)

## 1.1.0 - 2024-03-21
### Added
- Added support for CraftCMS v5.x
- Added support for CKEditor fields [Issue #21](https://github.com/convergine/craft-content-buddy/issues/21)

### Fixed
- Fixed error installing in Docker [Issue #22](https://github.com/convergine/craft-content-buddy/issues/22)

## 1.0.9 - 2024-03-05
### Fixed
- Fixed issue with TranslateRecord migration [Issue #20](https://github.com/convergine/craft-content-buddy/issues/20)

### Changed
- Updated to support the latest GPT models and Stability.AI engines.

## 1.0.8 - 2024-02-02
### Added
- Added auto-translate feature for multi-site CraftCMS instances

### Fixed
- Fixed issue when custom prompt template exceeds 255 characters [Issue #16](https://github.com/convergine/craft-content-buddy/issues/16)
- Fixed issue with multi-site [Issue #19](https://github.com/convergine/craft-content-buddy/issues/19)

## 1.0.7 - 2023-09-13
### Fixed
- Fixed issue with using translation prompt in 1.0.6 [Issue #15](https://github.com/convergine/craft-content-buddy/issues/15)

## 1.0.6 - 2023-08-24
### Fixed
- Fixed path that was hard coded in the plugin, causing issues with with non standard /admin path. [Issue #12](https://github.com/convergine/craft-content-buddy/issues/12)
- Fixed issue with translations not using the correct prompt. [Issue #13](https://github.com/convergine/craft-content-buddy/issues/13)
- Fixed incorrect ChatGPT error message display introduced in previous version. [Issue #14](https://github.com/convergine/craft-content-buddy/issues/14)

## 1.0.5 - 2023-08-10
### Added
- Added Image Generation Settings: Choose between different Image Generation providers, such as OpenAI or Stability.AI (Stable Diffusion).
- New Single Image Generation Feature: Easily generate a single image based on selected text. For optimized results, first use the "generate image idea" option with your chosen text. Then, with the generated image prompt, select "generate image on this" to create your final image.

## 1.0.4 - 2023-08-01
### Added
- Added Matrix block support.

### Fixed
- Fixed content generation error when no site exists with the hardcoded id "1". (Thanks to @edbarbe for code contribution).

## 1.0.3 - 2023-07-12
### Fixed
- Fixed composer.json file to include the correct version of the plugin for auto-releases.

## 1.0.2 - 2023-07-11

### Added
- Added gpt-4 to the selectable models in API settings.
- Added support for Craft's 'title' field (Thanks to @nitech).

### Fixed
- Fixed issue with overlapping field character counter (Thanks to @nitech).
- Fixed issue with Craft Commerce compatibility, specifically with categories (Thanks to @nitech).
- Fixed issue with translations dropdown showing duplicate languages.

### Changed
- Translation dropdown now shows current site language at the top of the dropdown for convenience.

## 1.0.1 - 2023-07-06
### Fixed
- Fixed issue with new prompt templates not being saved properly.
- Fixed issue with Craft Commerce compatibility, specifically with product entries (Thanks to @nitech for reporting this issue).

### Changed
- Modified the context menu to be more compact.
- Translation options are now showing up in a separate dropdown (Thanks to @nitech for suggestion).

## 1.0.0 - 2023-06-19
### Added
- Initial release
