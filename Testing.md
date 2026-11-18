# Testing

## Regression suite

The project ships a dependency-free regression suite:

```bash
php tests/run.php
```

It uses an isolated SQLite database in the system temp directory and skips development seed data by setting `APP_ENV=production`. The suite currently runs **33 checks** covering:

- Identifier rules (10-digit SIM limit, alphanumeric hard-drive serials, numeric FLS/camera serials) and VAT bounds
- VAT persistence
- Camera-only installation: hard-drive link, no device SIM, camera SIM assigned, stock consumed
- Rejection of a device SIM on a camera-only installation
- Installed-quantity aggregation per product
- Deinstallation equipment picker options
- Deinstallation with an empty chassis, recorded removed item/product/hard-drive serial, stock restored, status changed, and deinstalled units excluded from installed counts
- Demand aggregates from requisitions and installations
- Workbook generation with the new export columns

A passing run ends with `All checks passed.` and exits 0.

## Linting

```bash
php -l app/models/Product.php
php -l app/models/GPSDevice.php
php -l app/controllers/InventoryController.php
```

CI runs the `php-lint` workflow on pushes and pull requests (`.github/workflows/php.yml`).

## Manual smoke test

Start the built-in server and sign in with the development administrator:

```bash
php -S 127.0.0.1:8000 -t public
```

Then load these screens and confirm they render and the expected controls are present:

- `index.php` — **Cost total** card
- `index.php?controller=inventory` — VAT columns, **Returned equipment** panel, **Download Excel**
- `index.php?controller=inventory&action=create` — VAT rate field, identifier rules per category
- `index.php?controller=gps&action=create` — hard-drive selector, device SIM hidden for camera-only packages
- `index.php?controller=gps&action=createBulk` — per-row hard-drive selector
- `index.php?controller=gps&action=deinstallations` — installed device/camera picker, optional chassis
- `index.php?controller=reports` — **Demand forecast** topic and suggested question

To verify the Excel export, download it and check the headers `Quantity Installed`, `Vat Rate` and `Selling Price Incl Vat`.

## Adding tests

Add new checks to `tests/run.php` using the `check($name, $condition)` helper. Keep tests isolated, avoid the development seed data, and delete the temporary SQLite file at the end.
