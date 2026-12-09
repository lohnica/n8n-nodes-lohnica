# Changelog

## 0.2.0

### Added

- Health Insurance → **Get** operation: look up a single statutory health insurance fund by its company number (Betriebsnummer).
- Calculation → **Health Insurance Name** additional field (`health-insurance-search`): select the fund by name (e.g. "Techniker") instead of its company number.

### Changed

- **Mini-Job** and **Flat-Rate Tax** are now only offered for Gross to Net. The API ignores them for Net to Gross and Cost to Net.
- **Employment Days** now defaults to 1 and is limited to 1–70, matching the API validation.
- Fixed the codex node identifier for the scoped package name (`@lohnica/n8n-nodes-lohnica.lohnica`).
- Upgraded `@n8n/node-cli` to 1.5.4 (`^1.5.4` instead of `*`) and built against `n8n-workflow` 3.5.2.
