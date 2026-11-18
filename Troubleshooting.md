# Troubleshooting

## Installation fails after upgrading to v1.1.0

**Symptom:** errors mentioning `hard_drive_product_id`, `vat_rate`, `removed_item` or `unknown column`.

**Fix:** MySQL deployments must apply `database/migrations/20261118_installation_hardware_pricing_returns.sql`. SQLite deployments upgrade automatically the next time the app opens the database — make sure `storage/` is writable.

## "No registered SIM lines are available" on the installation form

SIM choices only include active `Sim cards` products with stock greater than zero and a stored number. Add SIM lines in Inventory first, with a numeric identifier of **10 digits or fewer**.

## A SIM line is rejected as invalid

The identifier must be digits only and at most 10 digits. Longer numbers (for example with a `+` prefix or spaces) are rejected by both the browser and server-side validation. Strip formatting before saving.

## The hard-drive selector is empty

Hard drives are only offered for camera packages. Add an item in Inventory with category **Hard drives**, type **Hard drive**, a unique alphanumeric serial, and stock. The selector appears for `Camera only`, `Camera + Basic` and `Basic + FLS + Camera`.

## "A hard drive can only be assigned to an installation that includes a camera"

A hard drive was selected with a package that has no camera, or no camera was selected. Choose a camera package and a camera, or clear the hard drive.

## The deinstallation form says there are no devices to deinstall

Only installations with `status = installed` appear, and only those with a tracker IMEI or camera serial. Check the installation status and that the equipment has a serial recorded.

## Chassis number validation error after upgrading

Older clients may still send an empty chassis as required. v1.1.0 makes it optional; clear your browser cache and reload the deinstallation form. Existing history records are unaffected.

## Business insights returns "AI assistant is not configured"

Set `OPENROUTER_API_KEY` in `.env` (or the server environment) and optionally `OPENROUTER_MODEL`. Without it, the endpoint deliberately returns a clear configuration error rather than guessing.

## Insights answers have no demand figures

Demand forecasting uses `requisitions.installation_items` and `gps_devices.installed_at`. Ensure installation requisitions have quantities and installations have an installation date; otherwise the assistant reports insufficient data.

## 403 Forbidden on a module

The logged-in role lacks permission for that module. Check **Settings → Permissions** for the role, or sign in as an Administrator.

## 500 error after changing files

Check PHP error logs under `storage/logs/`, run `php -l` on the changed file, and verify that `storage/` and any configured upload directory are writable by the PHP process.

## Excel/CSV import fails

The importer needs PHP `ZipArchive` and `SimpleXML` for `.xlsx` files (CSV needs neither). Serialised categories require one item per row with a unique identifier; SIM lines must be 10 digits or fewer.
