# Ubuntu Install Guide

This is a manual, single-host installation guide for Ubuntu 24.04 LTS. Package availability and paths on other releases need checking. Commands assume a non-root deployment user with sudo, installation at `/var/www/nntmux`, and local database/Redis services. Do not run the fresh-install steps against an existing indexer.

Checked against application commit [`b105320`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96). The project also has managed deployment tooling; choose one approach rather than mixing lifecycle commands.

## Choose an installation method

- **Manual native install:** follow this page
- **Managed physical server:** the [native bare-metal guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/README.md#native-bare-metal-installation) provisions existing physical Ubuntu 24.04 amd64 hosts using Ansible; it has its own guarded install/update/backup/restore lifecycle and rejects unsupported targets
- **Docker development:** use the [Sail instructions](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/README.md#docker--development) and checked-in Compose/Makefile
- **Managed cloud deployment:** see the [repository deployment documentation](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/README.md); it includes provider-specific infrastructure, secrets, persistent storage and recovery requirements

A successful local test or provisioning preview does not establish that a production host is ready. Validate login, HTTPS, scheduler, queues, actual indexing, backup and restore before relying on it.

## Requirements

| Component | Current requirement / guidance |
|---|---|
| PHP | Composer requires `^8.4`; examples below use PHP 8.5, matching the native deployment tooling |
| Framework | Laravel 13 |
| Database | MariaDB 10.6+ or MySQL 8+; managed native deployment uses MariaDB 11.4 |
| Composer | 2.x |
| Node.js/npm | For the complete locked frontend toolchain, use Node 24.15+ within 24.x (or 22.22.2+ within 22.x), with npm 10+ |
| Redis | Needed for the Redis cache/session setup and Horizon workers below |
| Search | A configured Manticore or Elasticsearch service; see [Search Engines](Search-Engines) |
| Processing | tmux, provider NNTP access, archive/media tools for enabled processors |
| Capacity | Size for retention, group count and concurrency; the README suggests 16 GiB RAM / 4 cores / 100 GiB SSD for a small installation, not a guarantee of production capacity |

Vite and `laravel-vite-plugin` alone accept Node `^20.19.0 || >=22.12.0`, but the lockfile's `npm-check-updates` has a stricter engine range. Do not use the old Node 18/20 blanket requirement for a complete `npm ci` installation. The authoritative versions are in [`composer.json`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/composer.json) and [`package-lock.json`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/package-lock.json).

## 1. Prepare Ubuntu and PHP

Apply operating-system updates and reboot if required before installing the application. Use Ondřej Surý's current **packages.sury.org PHP repository**, following its [official setup instructions](https://packages.sury.org/php/README.txt). The repository now publishes Ubuntu suites, including [Ubuntu 24.04 `noble`](https://packages.sury.org/php/dists/noble/) and [Ubuntu 22.04 `jammy`](https://packages.sury.org/php/dists/jammy/); do not substitute a Debian suite on Ubuntu. This repository guidance was checked on 11 October 2026.

### If an older PHP PPA is already configured

Before the first `apt-get update`, inspect existing source entries:

```bash
grep -RniE 'ondrej/php|packages\.sury\.org/php' \
    /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

Disable the old Ondřej PHP Launchpad entries in both `.list` and deb822 `.sources` files as applicable. A file containing only that PHP repository can be renamed with a `.disabled` suffix; in a shared file, disable only the matching line or stanza. Preserve unrelated repositories. Do not purge PHP packages, use `ppa-purge`, disable signature checking, or keep duplicate old/new PHP sources as a migration shortcut. If a Sury source is already configured correctly, inspect and reuse it rather than creating a duplicate.

The pinned NNTmux Ansible package role still configures the Launchpad source in `/etc/apt/sources.list.d/nntmux-php.list`. Managed installations need that automation updated too, otherwise a later provisioning run can restore the obsolete source. The commands below describe the manual installation path.

### Configure the signed repository and install PHP

For the Ubuntu 24.04 installation covered by this guide:

```bash
sudo apt-get update
sudo apt-get install -y lsb-release ca-certificates curl git unzip

# Confirm this machine is Ubuntu 24.04 / noble before using the source below.
lsb_release -is
lsb_release -sc

# Install the maintainer's archive keyring from the official HTTPS endpoint.
# Run subsequent commands only if each preceding command succeeds.
keyring_dir=$(mktemp -d)
curl -fsSLo "$keyring_dir/debsuryorg-archive-keyring.deb" \
    https://packages.sury.org/debsuryorg-archive-keyring.deb
sudo dpkg -i "$keyring_dir/debsuryorg-archive-keyring.deb"

echo 'deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] https://packages.sury.org/php/ noble main' \
    | sudo tee /etc/apt/sources.list.d/php.list
sudo apt-get update

# Check the selected package versions and repository before installing.
apt-cache policy php8.5-cli php8.5-fpm
sudo apt-get install -y php8.5-cli php8.5-common php8.5-fpm php8.5-bcmath \
    php8.5-curl php8.5-gd php8.5-intl php8.5-mbstring php8.5-mysql \
    php8.5-xml php8.5-zip php8.5-redis php8.5-imagick
```

The `signed-by` path comes from the installed `debsuryorg-archive-keyring` package. Do not reuse the old PPA key or use `trusted=yes`. For another supported release, follow the maintainer's instructions with that release's actual codename and verify it exists in the [published suites](https://packages.sury.org/php/dists/). Adding a new source does not itself establish that every existing PHP package has been upgraded; review package policy and the proposed APT transaction first.

Check the active CLI and configuration files:

```bash
php -v
php --ini
php -m
```

Composer declares the complete required extension list, including bcmath, ctype, curl, exif, fileinfo, filter, gd, hash, iconv, intl, json, libxml, mbstring, mysqlnd, openssl, pcre, PDO/pdo_mysql, session, simplexml, sockets, sodium, SPL, xmlwriter and zlib. Some are bundled with PHP/common packages. Horizon also needs CLI process-control support; verify `pcntl` and `posix` are available. Imagick is the default image driver; `IMAGE_DRIVER=gd` is supported when you intentionally use GD instead.

Use the same supported PHP version for CLI and the web server. Tune separate CLI/FPM `php.ini` files for your workload. For example, CLI processing may need a larger memory budget than web requests; multiplying a large per-process limit by many workers can exhaust the host. Keep `display_errors=Off` for the public web application and use logs.

## 2. Database, Redis and helper tools

Install MariaDB from Ubuntu's packages, or use the [official MariaDB repository selector](https://mariadb.org/download/?t=repo-config) for a chosen supported version. Do not paste a repository for a different Ubuntu codename.

```bash
sudo apt install -y mariadb-server mariadb-client redis-server \
    nginx supervisor tmux ffmpeg mediainfo lame unrar
sudo systemctl enable --now mariadb redis-server
```

The archive package may require Ubuntu's appropriate repository component. Check installed programs rather than downloading an old version-specific RAR archive:

```bash
command -v unrar unzip ffmpeg ffprobe mediainfo lame timeout tmux
```

Secure the database installation using its supplied administrative procedure (`sudo mariadb-secure-installation` when available). Keep database, Redis and search ports off the public Internet.

Create a dedicated empty application database. The following uses TCP to `127.0.0.1`; use a matching database account host for a different socket/host setup:

```bash
sudo mariadb
```

```sql
CREATE DATABASE nntmux CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'nntmux'@'127.0.0.1' IDENTIFIED BY 'REPLACE_WITH_A_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON nntmux.* TO 'nntmux'@'127.0.0.1';
EXIT;
```

Record the real password securely and configure it in `.env`; do not reuse the example. Use [Database Tuning](Database-Tuning) for workload-specific sizing. In particular, preserve its cautions around `READ-COMMITTED`, row-based binary logging, and durability. Do not copy unsupported server options or large buffer values without checking the database version and available memory.

## 3. Composer, Node.js and source

Install Composer using [Installing Composer](Installing-Composer). Install Node.js using a supported method from [Node.js downloads](https://nodejs.org/en/download), matching the engine requirements above, then verify:

```bash
composer --version
node --version
npm --version
```

Create only the application directory with the intended ownership; do not change ownership of all `/var/www`:

```bash
sudo install -d -o "$USER" -g www-data -m 0755 /var/www/nntmux
git clone https://github.com/NNTmux/newznab-tmux.git /var/www/nntmux
cd /var/www/nntmux
cp .env.example .env
chmod 600 .env
```

For a controlled deployment, choose a reviewed release/commit and record `git rev-parse HEAD`. Do not overwrite an existing `.env` while updating.

## 4. Configure the environment

Edit `.env` privately. Replace its sample paths and credentials. See [Configuration](Configuration) for exact supported keys; a minimal production setup includes:

```env
APP_NAME=NNTmux
APP_ENV=production
APP_DEBUG=false
APP_URL=https://indexer.example.com
APP_TIMEZONE=UTC

DB_CONNECTION=mariadb
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nntmux
DB_USERNAME=nntmux
DB_PASSWORD="your-database-password"

ADMIN_USER=admin
ADMIN_PASS="your-unique-password-at-least-12-characters"
ADMIN_EMAIL=admin@example.com

NNTP_SERVER=news.provider.example
NNTP_PORT=563
NNTP_SSLENABLED=true
NNTP_USERNAME="your-provider-username"
NNTP_PASSWORD="your-provider-password"
NNTP_CONNECTIONS=1

CACHE_STORE=failover_redis_file
SESSION_DRIVER=redis
SESSION_SECURE_COOKIE=true
QUEUE_CONNECTION=redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_CLIENT=phpredis
HORIZON_QUEUES=api-audit,default,emails,incidents

PATH_TO_NZBS=/var/www/nntmux/storage/nzb/
COVERS_PATH=/var/www/nntmux/storage/covers/
TEMP_UNRAR_PATH=/var/www/nntmux/storage/tmp/unrar/
TEMP_UNZIP_PATH=/var/www/nntmux/storage/tmp/unzip/
```

Also select and configure your search backend using [Search Engines](Search-Engines). Start that service **before** `nntmux:deploy-init`, which creates its indexes. Use current metadata keys such as `TMDB_APIKEY`, `TVDB_APIKEY`, `OMDB_APIKEY` and `TRAKTTV_APIKEY` if you enable those providers.

Do not add a GitHub OAuth token just because the template includes a `COMPOSER_AUTH` placeholder. Remove the placeholder unless you have deliberately configured a real token for dependency access; protect any credential you do configure.

Install the locked PHP dependencies as the deployment user:

```bash
composer install --no-dev --optimize-autoloader
composer check-platform-reqs --no-dev
php artisan key:generate
```

This key-generation step is for this **new** installation only. Keep the same `APP_KEY` on every subsequent deployment and restore.

## 5. Writable directories and initial database setup

Create the configured writable directories and allow the deployment user and PHP's `www-data` group to access them:

```bash
mkdir -p storage/nzb storage/covers storage/tmp/unrar storage/tmp/unzip \
    storage/app/public storage/framework/cache/data storage/framework/sessions \
    storage/framework/views storage/logs bootstrap/cache _install
sudo chgrp -R www-data storage bootstrap/cache
find storage bootstrap/cache -type d -exec chmod 2775 {} +
find storage bootstrap/cache -type f -exec chmod 0664 {} +
sudo chgrp www-data .env
chmod 0640 .env
```

Keep application source owned by the deployment user. Run scheduler, queue and tmux processes under the intended application/deployment identity; align group membership and umasks so files stay writable across those processes. Do not use blanket `chmod 777` or make the entire source tree web-server-writable.

For this empty database, after search/database/Redis connectivity is configured:

```bash
php artisan config:clear
php artisan nntmux:deploy-init
```

The command validates the supplied key and administrator, refuses existing database tables/views or an installation marker, runs migrations/seeders, creates the administrator and search indexes, and records `_install/install.lock`. It preserves `APP_KEY`.

**If initialization fails, investigate first.** A failure can leave a partially initialized database; retrying is intentionally blocked. Recover an empty target explicitly only after confirming it contains no data you need. Do not delete the marker or database merely to bypass a guard.

**Legacy installer warning:** `php artisan nntmux:install` calls `migrate:fresh --seed`, which destroys the selected database's tables, and generates a new application key. `--yes` skips its confirmation. It is not an upgrade or repair command.

## 6. Build assets and cache production configuration

```bash
npm ci
npm run build
composer run production-optimize
```

The build runs `php artisan typescript:transform` before Vite, so a working PHP/application environment is required. Keep frontend devDependencies available during the build even when PHP dependencies use `--no-dev`. Do not serve the Vite development server in production.

## 7. Configure Nginx or Apache and HTTPS

Expose only `/var/www/nntmux/public`, never the project root. Laravel's [deployment guide](https://laravel.com/docs/13.x/deployment) explains the front-controller and writable-directory requirements.

### Nginx example

Create `/etc/nginx/sites-available/nntmux` with your actual hostname. This example includes the current HTTP `QUERY` body-size policy; the `map` is in Nginx's `http` context, outside `server`:

```nginx
map "$request_method:$http_content_length" $nntmux_query_body_status {
    default 0;
    "~^QUERY:$" 411;
    "~^QUERY:\d{5,}$" 413;
}

server {
    listen 80;
    listen [::]:80;
    server_name indexer.example.com;
    root /var/www/nntmux/public;
    index index.php;
    charset utf-8;
    client_max_body_size 100m;

    if ($nntmux_query_body_status = 411) { return 411; }
    if ($nntmux_query_body_status = 413) { return 413; }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    location = /index.php {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.5-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root/index.php;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
    }
    location ~ \.php$ { return 404; }
    location ~ /\.(?!well-known).* { deny all; }

    access_log /var/log/nginx/nntmux-access.log;
    error_log /var/log/nginx/nntmux-error.log;
}
```

The `/covers/...` application route can serve supported cover images from `storage/covers`; this minimal example lets Laravel handle it. Do not expose the whole storage directory. If you add static aliases, review which paths and file types become public.

Enable the site, resolve any conflicting default site, and validate before reloading:

```bash
sudo ln -s /etc/nginx/sites-available/nntmux /etc/nginx/sites-enabled/nntmux
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl restart php8.5-fpm
```

Set up TLS before signing in or using tokens. For a publicly reachable hostname that already points at this host, one option is:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d indexer.example.com
```

Verify the generated HTTPS site, redirect and renewal configuration. Keep `APP_URL` and `SESSION_SECURE_COOKIE` consistent with HTTPS.

### Apache alternative

Use Apache instead of Nginx if that is your supported stack. Point `DocumentRoot` and its matching `<Directory>` at `/var/www/nntmux/public`, enable rewrite handling for the checked-in `public/.htaccess`, and use supported PHP 8.4/8.5 through FPM or the matching Apache module. Do not serve the repository root or simultaneously bind Apache and Nginx to the same ports. Apply comparable TLS, upload and API method/body policies to your chosen server.

## 8. Queues and the scheduler

Run [Laravel Horizon](Laravel-Horizon) under Supervisor or an equivalent process manager for the Redis queues. Include mail queues if using their defaults, as shown above. Verify both its process status and actual queued work. Starting tmux does not start Horizon.

Install one scheduler entry for this manual installation, under the intended application user:

```cron
* * * * * cd /var/www/nntmux && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

Check `/usr/bin/php` is the PHP version you verified. Use `php artisan schedule:list` to inspect scheduled tasks. Do not add a duplicate cron entry if your managed/container deployment already runs a scheduler service.

The checked-in schedule performs statistics collection, service health checks, cleanup, search repair and tmux health checks; optional monitoring adds metrics export. A cron entry alone does not establish that these commands are succeeding, so check application logs and results.

## 9. Enable groups and start processing

Log in as the configured administrator, enable the groups you want to index, and review:

- `/admin/settings/ingestion`
- `/admin/settings/post-processing`
- `/admin/settings/metadata`
- `/admin/settings/tmux`

Start with low concurrency and respect your NNTP provider's connection limit. With tmux installed:

```bash
php artisan tmux:start
php artisan tmux:attach
php artisan tmux:health-check
```

Detach with the tmux prefix followed by `d` (the supplied config also enables `Ctrl+A` as a secondary prefix). Stop the application session with `php artisan tmux:stop`; do not kill every tmux session on the host.

`TMUX_SOCKET_NAME` defaults to empty. Use Artisan's attach command when a named socket is configured. If the packaged tmux is unsuitable, review `install_tmux.sh` before running it; that script builds a pinned tmux release and changes system packages, so it is an alternative to the package installation, not a compulsory second install.

See [Postprocessing](Postprocessing), [TV & Movie Processing](TV-Movie-Processing), [RapidYenc](RapidYenc) and [IRC Pre Channels](IRC-Pre-Channels) for their optional capabilities.

## 10. Verify and operate

Before opening the site to users:

- Confirm HTTPS login, a real search, NZB storage/download and a small controlled indexing run
- Check `php artisan horizon:status`, `php artisan schedule:list`, `php artisan redis:monitor --once` and the `/status` page
- Read `storage/logs/` and web/PHP service logs; a page loading does not prove workers are healthy
- Protect and test backups of the database, `.env`/`APP_KEY`, NZBs, covers and any other persistent user data
- Verify restore procedures on a separate target and check sufficient free space for migrations/backups
- Keep logs rotated through the logging/service configuration actually in use

For the optional Prometheus/Grafana stack, follow the [monitoring README](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/monitoring/README.md). It has native and Sail-specific installation modes and access-control requirements.

For an existing manual installation, follow the upgrade sequence below. Managed native/cloud deployments and containers retain their own release/rollback procedures; do not apply an in-place host checkout sequence to those deployments. See [Troubleshooting](Troubleshooting) for diagnostics.


## Upgrade an existing manual installation

This procedure is for an existing, unmanaged checkout such as `/var/www/nntmux`. It is a sequence to review and execute during a planned maintenance window, not an unattended script. **Stop on any failed step and leave writers stopped until the failure is understood.** Record which services were running so that intentionally disabled processing stays disabled.

### 1. Review the target and recovery plan

From the existing project directory, record the installed revision and inspect local changes:

```bash
cd /var/www/nntmux
git rev-parse HEAD
git status --short
git fetch --tags origin
```

Choose a full, reviewed commit available from your trusted repository. Replace the placeholder before running these commands:

```bash
target_commit=REPLACE_WITH_REVIEWED_FULL_COMMIT_HASH
git show --stat "$target_commit"
git diff HEAD "$target_commit" -- composer.json composer.lock package.json package-lock.json database/migrations .env.example
```

Resolve and preserve any local changes deliberately; do not force-reset, automatically stash/pop, or switch to an arbitrary moving branch. Confirm the target's PHP/extensions, Node/npm, database and search requirements. Review migration release notes, disk-space requirements and search schema changes before downtime.

Have a tested recovery method and secure backup destination ready. Preserve the database, `.env` including the original `APP_KEY`, `_install/install.lock`, NZBs, covers, uploaded/public storage and any other persistent files or deployment customizations. Record the old code revision and server/process-manager configuration. Keep a recoverable previous version of frontend assets and dependencies, or a verified way to rebuild them.

### 2. Enter maintenance, stop writers and take the recovery backup

Pause this application's scheduler entry/service and external restart automation first; do not stop unrelated host cron jobs. Then:

```bash
php artisan down --retry=60
php artisan tmux:stop --timeout=60
```

Confirm that tmux and its child workers actually stopped; canceling the prompt is not a completed stop. Drain/stop queue workers, standalone imports and any other database or search writers. For the Supervisor example on the [Horizon page](Laravel-Horizon):

```bash
sudo supervisorctl stop nntmux-horizon
sudo supervisorctl status nntmux-horizon
```

Use the real program/service name if different, allow enough shutdown time for active jobs, and confirm they have exited. `horizon:terminate` or `queue:restart` alone is insufficient when a process manager immediately starts another worker. Maintenance mode by itself does not stop all command-line writers.

With writers stopped, take and verify a consistent database backup and matching persistent-file/configuration backup using your tested backup tooling. Check available restore/rebuild space. Do not continue if the backup failed or you cannot restore it. Protect the backup permissions and never place `.env` or database dumps under `public/`.

### 3. Select the revision and install its locked dependencies

Clear compiled application caches while the old code/dependencies are still present:

```bash
php artisan config:clear
php artisan route:clear
php artisan view:clear
php artisan event:clear
```

Switch to the reviewed revision without forcing local changes away, then install that revision's locked dependencies:

```bash
git switch --detach "$target_commit"
composer install --no-dev --optimize-autoloader
composer check-platform-reqs --no-dev
```

Review new/renamed keys in `.env.example` and merge the required changes into the existing `.env` privately. **Do not copy the template over it or regenerate `APP_KEY`.** Preserve the real database/Redis/NNTP credentials, storage paths, public hostname, mail routing, proxy settings and passkey relying-party domain unless a separately planned configuration change requires otherwise. Verify the file's restricted ownership/permissions afterward.

### 4. Apply reviewed migrations and search-specific changes

```bash
php artisan config:clear
php artisan migrate:status
```

If the target includes the releases-table normalization or CBP storage rewrite, run its documented preflights while writers remain stopped:

```bash
php artisan releases:optimize-preflight
php artisan cbp:optimize-storage
```

These can scan large tables. Resolve reported issues and reserve rebuild space. The guarded CBP migration may require a deliberate `CBP_STORAGE_MIGRATION_EXECUTE=true` opt-in after backup/preflight; apply configuration changes before retrying it, and restore that setting to `false` afterward. Do not bypass free-space/preflight checks by default. The CBP hash migration merges duplicate data and explicitly cannot be undone by `migrate:rollback`; recovery requires the corresponding pre-migration backup.

Once the relevant prerequisites have passed:

```bash
php artisan migrate --force
php artisan migrate:status
```

Do not add `--seed` to routine upgrades, rerun initialization, or use `migrate:fresh`. Follow [Search Engines](Search-Engines) for any target-specific index changes and repopulation; an SQL migration alone does not establish a healthy search index. A full index drop is not a routine upgrade step.

### 5. Build, recache and restart the intended services

```bash
npm ci
npm run build
composer run production-optimize
```

Check that all commands succeeded. Gracefully reload the actual PHP-FPM service after code changes (for this guide, `sudo systemctl reload php8.5-fpm`) so cached code is refreshed. Start the queue process manager that was stopped:

```bash
sudo supervisorctl start nntmux-horizon
sudo supervisorctl status nntmux-horizon
```

This creates fresh Horizon workers on the new code. For a separately planned configuration-only reload without database maintenance, `php artisan horizon:terminate` or `php artisan queue:restart` lets existing workers finish and a configured process manager replace them; verify the replacements rather than assuming restart occurred.

Restore the original scheduler entry/service. Restart tmux only if it was intentionally running before maintenance, then reopen the site:

```bash
# Only when processing is intended to run:
php artisan tmux:start
php artisan up
```

### 6. Verify before declaring the upgrade complete

Check the web/API, login, search results, a controlled NZB download, queue consumption, scheduler activity, tmux state and logs. Confirm the installed commit matches the reviewed target:

```bash
git rev-parse HEAD
php artisan horizon:status
php artisan schedule:list
php artisan tmux:health-check
```

If a migration, asset build or service check failed, do not simply reopen the site or rerun fresh initialization. Keep the failed state and relevant logs available for diagnosis. Reverting PHP files alone is not a safe rollback after incompatible database changes; restore a tested, consistent combination of code, database and persistent data while preserving the matching original `APP_KEY`. See [Maintenance Mode](Maintenance-mode) for the maintenance boundaries.

## Sources

[Fresh deployment initializer](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/DeployInitialize.php), [legacy destructive installer](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InstallNntmux.php), [configuration template](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/.env.example), [routes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/web.php), [scheduler](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/console.php), and [bundled Nginx API policy](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/8.5/nginx.conf).
