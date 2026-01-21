# Odoo 19 URL Change: `/odoo` to `/app`

This document lists all files modified to change the Odoo backend URL from `/odoo` to `/app`.

## Summary

- **Original URL:** `http://127.0.0.1:8069/odoo`
- **New URL:** `http://127.0.0.1:8069/app`
- **Total Files Modified:** 24

---

## Modified Files

### 1. Core Odoo Server - Python Controllers (`/odoo/odoo-server/addons/web/controllers/`)

| # | File | Line(s) | Change Description |
|---|------|---------|-------------------|
| 1 | `home.py` | 40 | Redirect from `/` changed to `/app` |
| 2 | `home.py` | 46 | Route definition: `/odoo` → `/app`, `/odoo/<path:subpath>` → `/app/<path:subpath>` |
| 3 | `session.py` | 89 | Logout redirect default: `/odoo` → `/app` |
| 4 | `database.py` | 88 | Database creation redirect: `/odoo` → `/app` |
| 5 | `utils.py` | 146 | Comment: `"/odoo"-like url` → `"/app"-like url` |
| 6 | `utils.py` | 190 | Comment: `"/odoo"-like path` → `"/app"-like path` |
| 7 | `utils.py` | 236 | Login redirect: `/odoo` → `/app` |
| 8 | `webmanifest.py` | 33 | Shortcut URL: `/odoo?menu_id=` → `/app?menu_id=` |
| 9 | `webmanifest.py` | 47-48 | Manifest scope & start_url: `/odoo` → `/app` |
| 10 | `webmanifest.py` | 79 | Service-Worker-Allowed header: `/odoo` → `/app` |
| 11 | `webmanifest.py` | 85 | Comment: `'/odoo'` → `'/app'` |
| 12 | `webmanifest.py` | 94 | Offline route: `/odoo/offline` → `/app/offline` |
| 13 | `webmanifest.py` | 147 | Comment: `/odoo` → `/app` |

### 2. Core Odoo Server - JavaScript (`/odoo/odoo-server/addons/web/static/src/`)

| # | File | Line(s) | Change Description |
|---|------|---------|-------------------|
| 14 | `webclient/webclient.js` | 173 | Service worker scope: `/odoo` → `/app` |
| 15 | `webclient/menus/menu_helpers.js` | 37 | Menu href: `/odoo/` → `/app/` |
| 16 | `webclient/navbar/navbar.js` | 211 | Navbar href: `/odoo/` → `/app/` |
| 17 | `core/pwa/pwa_service.js` | 47 | PWA startUrl: `/odoo` → `/app` |
| 18 | `core/browser/router.js` | 119 | startUrl() function: `"odoo"` → `"app"` |
| 19 | `core/browser/router.js` | 188 | URL prefix check: `["odoo", "scoped_app"]` → `["app", "scoped_app"]` |
| 20 | `core/browser/router.js` | 234 | Comment: `/odoo` → `/app` |
| 21 | `core/browser/router.js` | 325-326 | pathname check: `/odoo` → `/app` |
| 22 | `core/browser/router.js` | 331 | pathname check: `/odoo` → `/app` |
| 23 | `service_worker.js` | 5 | homepageURL: `/odoo` → `/app` |
| 24 | `service_worker.js` | 62 | Comment: `/odoo` → `/app` |
| 25 | `service_worker.js` | 102 | Share target redirect: `/odoo` → `/app` |
| 26 | `views/fields/many2one/many2one.js` | 231 | Many2one link: `/odoo/` → `/app/` |

### 3. Enterprise Addons - Python Controllers (`/odoo/custom/addons/Enterprise/addons/web/controllers/`)

| # | File | Line(s) | Change Description |
|---|------|---------|-------------------|
| 27 | `home.py` | 40 | Redirect from `/` changed to `/app` |
| 28 | `home.py` | 46 | Route definition: `/odoo` → `/app`, `/odoo/<path:subpath>` → `/app/<path:subpath>` |
| 29 | `session.py` | 89 | Logout redirect default: `/odoo` → `/app` |
| 30 | `database.py` | 88 | Database creation redirect: `/odoo` → `/app` |
| 31 | `utils.py` | 146 | Comment: `"/odoo"-like url` → `"/app"-like url` |
| 32 | `utils.py` | 190 | Comment: `"/odoo"-like path` → `"/app"-like path` |
| 33 | `utils.py` | 236 | Login redirect: `/odoo` → `/app` |
| 34 | `webmanifest.py` | 33 | Shortcut URL: `/odoo?menu_id=` → `/app?menu_id=` |
| 35 | `webmanifest.py` | 47-48 | Manifest scope & start_url: `/odoo` → `/app` |
| 36 | `webmanifest.py` | 79 | Service-Worker-Allowed header: `/odoo` → `/app` |
| 37 | `webmanifest.py` | 85 | Comment: `'/odoo'` → `'/app'` |
| 38 | `webmanifest.py` | 94 | Offline route: `/odoo/offline` → `/app/offline` |
| 39 | `webmanifest.py` | 147 | Comment: `/odoo` → `/app` |

### 4. Enterprise Addons - JavaScript (`/odoo/custom/addons/Enterprise/addons/web/static/src/`)

| # | File | Line(s) | Change Description |
|---|------|---------|-------------------|
| 40 | `webclient/webclient.js` | 173 | Service worker scope: `/odoo` → `/app` |
| 41 | `webclient/menus/menu_helpers.js` | 37 | Menu href: `/odoo/` → `/app/` |
| 42 | `webclient/navbar/navbar.js` | 211 | Navbar href: `/odoo/` → `/app/` |
| 43 | `core/pwa/pwa_service.js` | 47 | PWA startUrl: `/odoo` → `/app` |
| 44 | `core/browser/router.js` | 119 | startUrl() function: `"odoo"` → `"app"` |
| 45 | `core/browser/router.js` | 188 | URL prefix check: `["odoo", "scoped_app"]` → `["app", "scoped_app"]` |
| 46 | `core/browser/router.js` | 234 | Comment: `/odoo` → `/app` |
| 47 | `core/browser/router.js` | 325-326 | pathname check: `/odoo` → `/app` |
| 48 | `core/browser/router.js` | 331 | pathname check: `/odoo` → `/app` |
| 49 | `service_worker.js` | 5 | homepageURL: `/odoo` → `/app` |
| 50 | `service_worker.js` | 62 | Comment: `/odoo` → `/app` |
| 51 | `service_worker.js` | 102 | Share target redirect: `/odoo` → `/app` |
| 52 | `views/fields/many2one/many2one.js` | 231 | Many2one link: `/odoo/` → `/app/` |

### 5. Website Module (`/odoo/odoo-server/addons/website/`)

| # | File | Line(s) | Change Description |
|---|------|---------|-------------------|
| 53 | `models/website.py` | 1350 | Link URL: `/odoo/` → `/app/` |
| 54 | `models/website.py` | 1764 | Action URL: `/odoo/action-` → `/app/action-` |
| 55 | `controllers/main.py` | 197 | Login redirect: `/odoo?` → `/app?` |
| 56 | `controllers/main.py` | 359 | Configurator URL: `/odoo/action-` → `/app/action-` |
| 57 | `controllers/main.py` | 698 | View redirect: `/odoo/ir.ui.view/` → `/app/ir.ui.view/` |

---

## Complete File List (Unique Files)

### Python Files (12 unique files)

| # | Full Path |
|---|-----------|
| 1 | `/odoo/odoo-server/addons/web/controllers/home.py` |
| 2 | `/odoo/odoo-server/addons/web/controllers/session.py` |
| 3 | `/odoo/odoo-server/addons/web/controllers/database.py` |
| 4 | `/odoo/odoo-server/addons/web/controllers/utils.py` |
| 5 | `/odoo/odoo-server/addons/web/controllers/webmanifest.py` |
| 6 | `/odoo/odoo-server/addons/website/models/website.py` |
| 7 | `/odoo/odoo-server/addons/website/controllers/main.py` |
| 8 | `/odoo/custom/addons/Enterprise/addons/web/controllers/home.py` |
| 9 | `/odoo/custom/addons/Enterprise/addons/web/controllers/session.py` |
| 10 | `/odoo/custom/addons/Enterprise/addons/web/controllers/database.py` |
| 11 | `/odoo/custom/addons/Enterprise/addons/web/controllers/utils.py` |
| 12 | `/odoo/custom/addons/Enterprise/addons/web/controllers/webmanifest.py` |

### JavaScript Files (14 unique files)

| # | Full Path |
|---|-----------|
| 1 | `/odoo/odoo-server/addons/web/static/src/webclient/webclient.js` |
| 2 | `/odoo/odoo-server/addons/web/static/src/webclient/menus/menu_helpers.js` |
| 3 | `/odoo/odoo-server/addons/web/static/src/webclient/navbar/navbar.js` |
| 4 | `/odoo/odoo-server/addons/web/static/src/core/pwa/pwa_service.js` |
| 5 | `/odoo/odoo-server/addons/web/static/src/core/browser/router.js` |
| 6 | `/odoo/odoo-server/addons/web/static/src/service_worker.js` |
| 7 | `/odoo/odoo-server/addons/web/static/src/views/fields/many2one/many2one.js` |
| 8 | `/odoo/custom/addons/Enterprise/addons/web/static/src/webclient/webclient.js` |
| 9 | `/odoo/custom/addons/Enterprise/addons/web/static/src/webclient/menus/menu_helpers.js` |
| 10 | `/odoo/custom/addons/Enterprise/addons/web/static/src/webclient/navbar/navbar.js` |
| 11 | `/odoo/custom/addons/Enterprise/addons/web/static/src/core/pwa/pwa_service.js` |
| 12 | `/odoo/custom/addons/Enterprise/addons/web/static/src/core/browser/router.js` |
| 13 | `/odoo/custom/addons/Enterprise/addons/web/static/src/service_worker.js` |
| 14 | `/odoo/custom/addons/Enterprise/addons/web/static/src/views/fields/many2one/many2one.js` |

---

## Post-Change Instructions

1. **Restart Odoo Server**
   ```bash
   sudo systemctl restart odoo
   # or
   ./odoo-bin -c /path/to/odoo.conf
   ```

2. **Clear Browser Cache**
   - Press `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac) for hard refresh
   - Or open in Incognito/Private browsing mode

3. **Unregister Old Service Worker** (if issues persist)
   - Open browser DevTools (F12)
   - Go to Application tab → Service Workers
   - Click "Unregister" on any existing service workers
   - Refresh the page

4. **Access New URL**
   ```
   http://127.0.0.1:8069/app
   ```

---

## Modules Affected

| Module | Location |
|--------|----------|
| `web` | `/odoo/odoo-server/addons/web/` |
| `web` (Enterprise) | `/odoo/custom/addons/Enterprise/addons/web/` |
| `website` | `/odoo/odoo-server/addons/website/` |

---

## Notes

- The `/web` route still works as an alternative entry point
- All internal navigation now uses `/app` prefix
- PWA (Progressive Web App) scope updated to `/app`
- Service worker updated to cache `/app` pages

---

*Generated: 2026-01-21*
