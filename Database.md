# Database

iTrack Zimbabwe uses PDO with either SQLite (local default) or MySQL (production). The MySQL reference schema is [`database/schema.sql`](https://github.com/PraiseTechzw/itrack-zimbabwe/blob/main/database/schema.sql); incremental upgrades live in `database/migrations/`. SQLite databases are created and upgraded automatically by `app/config/database.php` on first use.

## Core tables

| Table | Purpose |
|---|---|
| `products` | Inventory register: `item_category`, `item_type`, `imei` (serial / SIM number), `cost_price`, `selling_price`, `vat_rate`, `opening_stock`, `reorder_level`, `status` |
| `gps_devices` | Installations: package type, tracker/camera/FLS/SIM/hard-drive product IDs and serial snapshots, client and staff IDs, vehicle details, `status`, `installed_at`, `deinstalled_at` |
| `deinstallations` | Removal history: selected `removed_item` (`tracker`/`camera`), `product_id`, serials, hard-drive serial, registration, optional chassis, reason, acting user |
| `requisitions` | Installation and other-item requests; `installation_items` stores requested tracker/camera/FLS/SIM quantities as JSON |
| `approvals` | Requisition decisions |
| `sales`, `sale_items` | Sales with optional `installation_id` link |
| `purchase_orders`, `purchase_order_items` | Procurement |
| `invoices`, `payments`, `expenses`, `petty_cash`, `cash_book` | Accounting |
| `clients`, `suppliers`, `users` | Parties and access |
| `roles`, `permissions`, `role_permissions` | Role/module permissions |
| `stocks`, `stock_movements` | Secondary warehouse quantity views |
| `reports` | Saved report metadata |

## Stock model

The authoritative stock quantity is `products.opening_stock`. Installing an item calls `Product::consume()` (decrement, guarded by an availability check); deinstalling or deleting an active installation calls `Product::restore()` (increment). All of a removal's stock changes and its history record are written in one transaction.

## Item categories and identifiers

| Category | Identifier rule |
|---|---|
| `Tracker` | Optional numeric IMEI/serial |
| `FLS`, `Cameras` | Required unique numeric serial |
| `Hard drives` | Required unique alphanumeric serial |
| `Sim cards` | Required unique number, **maximum 10 digits** |

Validation is centralised in `Product::identifierRules()` and `Product::identifierError()` and shared by the single-item form, bulk import and edit paths.

## Migrations

Apply MySQL migrations in filename order after upgrading an existing deployment:

- `20261013_*` – device details, IMEI, VAT options, GPS package field
- `20261019_*` – SIM numbers, password reset tokens
- `20261022_*` – installations/inventory/invoice links, SIM card merge
- `20261111_*` – installation/deinstallation/requisition workflow fields
- `20261112_*` – requisition form fields
- **`20261118_installation_hardware_pricing_returns.sql`** – v1.1.0: adds `products.vat_rate`, `gps_devices.hard_drive_product_id` / `hard_drive_serial`, deinstallation return columns, and makes `deinstallations.chassis_number` nullable

SQLite users do not apply these manually: `Database::initializeSchema()` calls `ensure*()` helpers that add missing columns to existing tables, so a v1.1.0 upgrade is automatic on the next request.

## Useful queries

**Installed quantity per product** (used by the Excel export):

```sql
SELECT product_id, COUNT(*) AS quantity_installed FROM (
  SELECT tracker_product_id AS product_id FROM gps_devices WHERE status = 'installed' AND tracker_product_id IS NOT NULL
  UNION ALL SELECT fls_product_id FROM gps_devices WHERE status = 'installed' AND fls_product_id IS NOT NULL
  UNION ALL SELECT camera_product_id FROM gps_devices WHERE status = 'installed' AND camera_product_id IS NOT NULL
  UNION ALL SELECT sim_product_id FROM gps_devices WHERE status = 'installed' AND sim_product_id IS NOT NULL
  UNION ALL SELECT camera_sim_product_id FROM gps_devices WHERE status = 'installed' AND camera_sim_product_id IS NOT NULL
  UNION ALL SELECT hard_drive_product_id FROM gps_devices WHERE status = 'installed' AND hard_drive_product_id IS NOT NULL
) installed GROUP BY product_id;
```

**Demand signal for insights:** `Report::aiInsightsData()` reads requested quantities from `requisitions.installation_items` and fulfilled quantities from `gps_devices` over rolling 30-day windows, grouped by product category.
