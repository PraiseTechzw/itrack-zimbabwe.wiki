# iTrack Zimbabwe

**iTrack Zimbabwe** is a lightweight PHP 8.1+ ERP-style operations platform for inventory, tracker and camera installations, removals, procurement, sales, accounting, requisitions, reporting, and users. It uses a small MVC structure with PDO and runs locally on SQLite or on MySQL in production.

Current release: **[v1.1.0](https://github.com/PraiseTechzw/itrack-zimbabwe/releases/tag/v1.1.0)** (2026-11-18).

## Quick start

```bash
git clone https://github.com/PraiseTechzw/itrack-zimbabwe.git
cd itrack-zimbabwe
php -S 127.0.0.1:8000 -t public
```

Open `http://127.0.0.1:8000/login.php`. On first run the local SQLite database and a development administrator (`admin@itrack.local` / `password`) are created automatically. See [Installation](Installation) for configuration and MySQL setup.

## What's in v1.1.0

- Camera-only installations use only the camera SIM line — no device SIM line.
- Camera installations can link a serialised **hard drive** from inventory.
- SIM lines are limited to **10 digits**; hard-drive serials are alphanumeric.
- Inventory items carry **VAT**, and the register plus Excel export show VAT-inclusive pricing.
- The inventory Excel download includes **installed quantities** per item.
- The dashboard value card and inventory stock-value stat are now **Cost total**.
- **Chassis number is optional** on deinstallation, and removals pick a specific installed tracker or camera.
- Returned equipment is listed on the Inventory page after a deinstallation.
- AI business insights forecast the most common **tracker, camera and FLS demand** from requisition and installation data in the database.

Full notes: [Releases](Releases) · [Changelog](Changelog).

## Wiki contents

| Page | What it covers |
|---|---|
| [Installation](Installation) | Requirements, `.env`, SQLite/MySQL, first run |
| [Features](Features) | Every module and workflow, including v1.1.0 changes |
| [Settings & alerts](Settings) | Application settings, reorder thresholds and low-stock alerts |
| [Architecture](Architecture) | Request flow, MVC layout, core components |
| [Database](Database) | Tables, migrations and the v1.1.0 upgrade path |
| [API](API) | JSON endpoints and security notes |
| [Development](Development) | Workflow, conventions, tests |
| [Testing](Testing) | How to run and extend the regression suite |
| [Deployment](Deployment) | Apache/Nginx/PHP-FPM, permissions, production checklist |
| [Security](Security) | Hardening and responsible disclosure |
| [Troubleshooting](Troubleshooting) | Common setup and runtime problems |
| [FAQ](FAQ) | Short answers to frequent questions |
| [Contributing](Contributing) | Pull-request and review expectations |
| [Code of Conduct](Code-of-Conduct) | Collaboration standards |
| [Releases](Releases) | Release history and upgrade notes |
| [Changelog](Changelog) | Full formal changelog |

## Project links

- [Source repository](https://github.com/PraiseTechzw/itrack-zimbabwe)
- [Issues](https://github.com/PraiseTechzw/itrack-zimbabwe/issues)
- [Pull requests](https://github.com/PraiseTechzw/itrack-zimbabwe/pulls)
- [Project board](https://github.com/users/PraiseTechzw/projects/6)
- [Releases](https://github.com/PraiseTechzw/itrack-zimbabwe/releases)
