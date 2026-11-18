# Releases

Release notes are published on the [GitHub Releases page](https://github.com/PraiseTechzw/itrack-zimbabwe/releases). This page summarises them for wiki readers. Full detail is in [Changelog](Changelog).

## [v1.1.0](https://github.com/PraiseTechzw/itrack-zimbabwe/releases/tag/v1.1.0) — 2026-11-18

Delivered by [PR #12](https://github.com/PraiseTechzw/itrack-zimbabwe/pull/12), closing issues #3–#11 across milestones M1–M3.

**Added**
- Camera hard-drive support: a serialised `Hard drives` inventory category linked to camera installations.
- VAT on inventory items, with VAT-inclusive selling price in the register and export.
- Installed quantities in the downloadable inventory workbook.
- Database-backed tracker/camera/FLS demand aggregates and forecasting in business insights.
- Returned-equipment panel in Inventory and a device/camera picker for deinstallations.
- `php tests/run.php` regression suite (33 checks).

**Changed**
- Camera-only installations no longer offer a device SIM line.
- SIM line identifiers limited to 10 digits.
- Dashboard and inventory value labels changed to **Cost total**.

**Fixed**
- Chassis number is optional at deinstallation.
- Deinstallation records the specific item removed and restores equipment exactly once.

**Upgrade:** apply `database/migrations/20261118_installation_hardware_pricing_returns.sql` on MySQL. SQLite upgrades automatically.

## [v1.0.1](https://github.com/PraiseTechzw/itrack-zimbabwe/releases/tag/v1.0.1) — 2026-11-02

- Added the MIT License and declared it in `composer.json`.
- Updated the README licence badge and licence section.

## [v1.0.0](https://github.com/PraiseTechzw/itrack-zimbabwe/releases/tag/v1.0.0) — 2026-11-02

First formal release: authentication, role-based access, inventory, installations, clients, suppliers, purchases, sales, requisitions, accounting, reports with PDF/XLSX exports, optional OpenRouter insights, JSON APIs, SQLite/MySQL support, documentation and a full screenshot gallery.
