# UPDATE.md — Change Log

Every change we make to this project gets logged here (newest on top).
Use this to keep track of what changed, why, and where it was changed —
especially the changes made **directly in Azure** that don't show up in git.

---

## 2026-12-06 — Fixed Azure deployment (500/404 errors)

**Commit:** `24cc593` — pushed to `main` (CI/CD deploy: success)

### Problem
- Site returned errors on every page: Laravel threw `Please provide a valid cache path` (500), which Azure's nginx hid as its own `404 Not Found` page.
- Non-root routes like `/login` and `/register` returned nginx 404s and never reached Laravel.

### Root causes
1. **Missing runtime directories on the server.** The repo only tracks `.gitignore` skeleton files inside `storage/framework/views`, `storage/framework/cache`, `storage/framework/sessions`, `storage/app`, and `bootstrap/cache` (git can't track empty dirs). GitHub's `actions/upload-artifact@v4` **excludes hidden files by default**, so those directories were never in the deploy artifact → Laravel had nowhere to compile Blade views → 500 on every request.
2. **Stock Azure nginx config had no `try_files` fallback** to `/index.php`, so pretty URLs (`/login`, `/register`, …) 404'd at nginx before reaching PHP. It also had `error_page 500 → /50x.html` (file doesn't exist) + `fastcgi_intercept_errors on`, which converted Laravel's 500s into nginx 404 pages.
3. **Fragile startup command (latent bug).** The old command chained `sed && artisan storage:link && nginx reload` — if `storage:link` ever failed (e.g. dangling symlink), nginx never reloaded and the container served the stock config after a restart.

### Changes in git
| File | Change |
|---|---|
| `.github/workflows/main_pupsrc-letterdms.yml` | New step before artifact upload: `mkdir -p` all Laravel runtime dirs and touch a **visible** `deploy-placeholder.txt` in each, so the dirs survive `upload-artifact`'s hidden-file exclusion. |
| `default` | Added `port_in_redirect off;` (directive from Azure's stock config; prevents `:8080` leaking into redirects). |

### Changes made directly in Azure (NOT in git — Azure App Service startup command)
Set via `az webapp config set --generic-configurations` on `pupsrc-letterdms` (rg `pup-letterdms-rg`). The command now runs on every app start:

1. `mkdir -p` all runtime dirs (`storage/framework/views`, `cache/data`, `cache/locks`, `sessions`, `testing`, `storage/app/public`, `storage/app/private`, `storage/logs`, `bootstrap/cache`)
2. `chmod -R 777 storage bootstrap/cache`
3. Installs the repo's `default` file as `/etc/nginx/sites-available/default` (falls back to the old `sed` root-replacement if the file is missing)
4. `nginx -t && service nginx reload` (validates config before reload)
5. `php artisan storage:link --force || true` (never blocks the reload)

Also captured Azure's stock nginx config to `/home/site/nginx-stock.conf` on the server for reference (root `/home/site/wwwroot`, `listen 8080`, no `try_files`).

### Verified
- All routes respond correctly (`/`, `/login`, `/register` → 200; protected pages → 302 auth redirect)
- Admin and student logins work end-to-end (302 → dashboard renders, DB session works)
- Full CI/CD run passed and storage dirs survived the redeploy
- `storage/logs/laravel.log` clean — no errors since the fix

---

## 2026-12-06 — Nginx routing, Vite build, trusted proxies (earlier work)

**Commits:** `6fe7fe9`, `fd8ae25`, `0a8be9b` — pushed to `main`

- `app/Providers/AppServiceProvider.php`, `bootstrap/app.php` — trust Azure's proxy headers so HTTPS/URLs generate correctly behind the load balancer.
- `.github/workflows/main_pupsrc-letterdms.yml` — added the GitHub Actions build/deploy workflow (composer install + npm build + deploy to Azure).
- `default` — added the Laravel nginx server block (`try_files … /index.php`, PHP-FPM pass to `127.0.0.1:9000`).

---

*Template for future entries:*

```
## YYYY-MM-DD — Short title of the change

**Commit:** `<hash>` — pushed to `main` (or: Azure-only, no commit)

### Problem
What was broken / why we changed it.

### Changes in git
| File | Change |
|---|---|

### Changes made directly in Azure (NOT in git)
(if any: app settings, startup command, firewall rules, etc.)

### Verified
How we confirmed it works.
```
