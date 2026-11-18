# Settings & low-stock alerts

The **Settings** page (Administrators and Directors) is the control centre for the application. Values are stored in the `app_settings` table and override environment defaults, so changes apply immediately without editing `.env`.

## Sections

| Section | What it controls |
|---|---|
| General | Application name, tagline, public URL for password resets, staff registration toggle, debug logging |
| Company details | Company name, address, phone, email, TIN, VAT number and bank details printed on tax invoices |
| Inventory & low-stock alerts | Master alert switch, default reorder level, whether banners appear on Dashboard and Inventory |
| Notifications & email | Sender address, alert recipients, email alert toggle, throttle interval, last-sent time |
| Currency & VAT | Currency code/symbol and default VAT rate for new inventory items |
| Security & access | Minimum password length, session lifetime and failed-login limit |
| System information | Environment, database driver, PHP version, Resend status and shortcuts |

## How low-stock alerts work

1. Every inventory item can have its own **Reorder level** (editable in single and bulk inventory screens).
2. If an item has no specific level (value `0`), the **Default reorder level** from Settings is used.
3. An item is "low" when `stock <= effective reorder level`. Only active items count.
4. When alerts are enabled, a banner lists affected items on the Dashboard and/or Inventory according to the toggles.
5. If email alerts are enabled and valid recipients are configured, a summary is sent through Resend, at most once per configured interval. "Send alert email now" forces a check immediately.

The Settings **Low-stock watch** card always previews the items currently at or below their threshold, marking whether each uses its own level or the global default.

## Recommended defaults

- Default reorder level: `5`
- Email interval: `24` hours
- Registration: off in production
- Minimum password length: at least `12`

## Upgrading MySQL

Apply `database/migrations/20261118_app_settings_low_stock_alerts.sql`. SQLite upgrades automatically on next request. Existing data is untouched; defaults are supplied in code.
