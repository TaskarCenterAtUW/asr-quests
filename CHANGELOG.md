<!-- @format -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/) and [Conventional Commits](https://www.conventionalcommits.org/).

## Creator: [Unreleased]

### Changed

- Restyled the Creator with the TDEI Design System colours, fonts, corners and shadows in light, dark and auto themes
- Changed the header logo to a round icon with a white ring, and set the header title and buttons to the design system's header style
- Replaced text arrows, plus signs and close marks with line icons
- Changed "Copied!" to "Copied to clipboard" and "Add condition" to "Add Condition"

### Added

- Added visible keyboard focus rings to the skip link, element info button and dependency panel close button

## Creator: [v0.12.3] - 2026-11-15

### Fixed

- Fixed serialization of multi-value quest dependencies after element reordering

## Creator: [v0.12.2] - 2026-10-26

### Fixed

- Fixed quest dependency loss when reordering elements

## Creator: [v0.12.1] - 2026-10-12

### Fixed

- Fixed Quest Presets dropdowns not reopening after switching between elements

## Creator: [v0.12.0] - 2026-10-12

### Added

- Added support for LFQD Schema v3.2.1

## Schema: [v3.2.1] - 2026-10-12

### Changed

- Lowered minimum supported `recency_period` value to 0 days, which makes all quests immediately re-surveyable even if all questions for an element have been answered

## Creator: [v0.11.0] - 2026-10-05

### Added

- Added a "Minify" toggle to the Export panel that updates the JSON preview and export output
- Added internal links from validation errors to corresponding fields in the editor

### Changed

- Shortened the clipboard export button label to "Copy"
- Improved validation error breadcrumb display
- Improved code formatting consistency

### Fixed

- Fixed empty strings not raising validation errors

## Creator: [v0.10.0] - 2026-09-16

### Added

- Added an option to load an existing quest definition directly from the clipboard

### Changed

- Updated UI to improve use of screen space and emphasize presets
- Updated the quest review prompt for LFQD Schema v3.2.0

### Fixed

- Fixed quest preset dependencies being exported with a `null` question ID when dependent quests were added individually

## Creator: [v0.9.1] - 2026-09-16

### Added

- Added link to user manual on the TCAT Wiki

### Changed

- Added explanatory text that AutoCapture quests are currently sidewalks-only
- Implemented minor UI density improvements

## Creator: [v0.9.0] - 2026-09-03

### Added

- Added buttons for duplicating elements, quests, answer choices, feature presets, and custom icons

## Creator: [v0.8.0] - 2026-09-03

### Added

- Added drag-and-drop reordering for elements, quests, answer choices, feature presets, and custom icons

## Creator: [v0.7.1] - 2026-09-03

### Fixed

- Fixed validation panel missing scrolling functionality
- Fixed validation panel missing word wrap

## Creator: [v0.7.0] - 2026-08-31

### Added

- Added support for AutoCapture quest type

## Creator: [v0.6.1] - 2026-08-20

### Fixed

- Fixed the brief layout jump and preview flicker when editing Custom Icons URL fields
- Improved UI when broken images are specified
- Displayed one-based array numbers in validation issue paths to match the Creator UI
- Fixed Feature Presets tag key inputs losing focus and reordering tag rows while typing
- Fixed the resurvey interval default hint being stored as a literal value instead of an integer

## Creator: [v0.6.0] - 2026-08-20

### Added

- Added UI hints for ideal file type, file size, format, and dimensions for custom preset icons, quest icons, and quest images

### Fixed

- Corrected the Creator store test for the initial v3.2.0 definition shape.

## Creator: [v0.5.0] - 2026-08-17

### Changed

- Updated Creator to support LFQD Schema v3.2.0

## Schema: [v3.2.0] - 2026-07-30

### Changed

- Updated schema to v3.2.0 with support for feature presets, custom icons, and recency period customization
