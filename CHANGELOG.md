# Changelog

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- 6 obligation families: governance · risk-management · third-party-ai · testing-validation · consumer-protection · state-doi-examination-readiness.
- ~30 required evidence kinds across the 6 families.
- Freshness windows aligned to NAIC examination cycle (~3 years), quarterly testing cadence, twice-yearly model-risk review.
- Decision document requirements (when gap present).
- Audit-stream emission conventions (`naic_readiness.bundle_published` / `gap_detected` / `remediation_committed`).
- ed25519 signature requirement.
- Canonical example: Coastguard Insurance 2026 Q4 NAIC readiness bundle, 13 items, two in-scope AI systems (VendorI ClaimsTriage v3.x + internal RatingEngine v7.4).

### Not yet

- State-specific overlays as separate profile variants (NY DFS CL 7 specifics, CO 3 CCR 702-10 specifics).
- Lines-of-business-specific overlays.
- Reinsurer-specific overlay.
