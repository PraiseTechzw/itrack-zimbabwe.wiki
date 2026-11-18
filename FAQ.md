# Frequently asked questions

### What is iTrack Zimbabwe?
A PHP-based operations platform for tracking inventory and field installations of trackers, cameras, FLS units and SIM lines, with sales, purchases, accounting, requisitions and reporting.

### Which database does it use?
SQLite by default for local development (created automatically under `storage/`), and MySQL for production via `database/schema.sql` and the versioned migrations.

### What changed in v1.1.0?
See [Releases](Releases) and [Home](Home). In short: camera hard drives and SIM cleanup, VAT, installed quantities in Excel, optional chassis + equipment picker for deinstallations, a returned-equipment panel, and demand forecasting in business insights.

### Do I have to run migrations manually?
Only on MySQL. SQLite upgrades its schema automatically on next use. The v1.1.0 MySQL migration is `20261118_installation_hardware_pricing_returns.sql`.

### Why can't I enter a SIM number with more than 10 digits?
v1.1.0 enforces a 10-digit limit on SIM line identifiers in both the forms and the server-side validation.

### Can a hard drive be attached to a tracker-only installation?
No. Hard drives are only valid on packages that include a camera.

### Is the chassis number required when removing a device?
No. Since v1.1.0 it is optional; the vehicle registration and removal date are still required.

### What happens to equipment when I deinstall something?
All equipment linked to that installation (tracker, FLS, camera, SIM lines and hard drive) is returned to inventory in one transaction, and the removal is recorded with the specific item you picked.

### Where do I see returned items?
On the Inventory page, under **Returned equipment**. The stock quantities of the returned products also increase.

### How does the demand forecast work?
Business insights receive aggregated requested quantities from installation requisitions and fulfilled installation counts from `gps_devices`, grouped into recent and previous 30-day windows. The assistant compares them and forecasts likely demand for trackers, cameras and FLS. No customer names or generated SQL are used.

### Is the AI assistant required?
No. It is optional and only works when `OPENROUTER_API_KEY` is configured. All other modules work without it.

### How do I run the tests?
`php tests/run.php` — 33 checks, no Composer dependencies required. See [Testing](Testing).

### Where do I report a bug?
Use the [bug report issue template](https://github.com/PraiseTechzw/itrack-zimbabwe/issues/new/choose), or see [Security](Security) for private vulnerability reports.
