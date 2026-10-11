# Troubleshooting

Start with the component that is failing. A working website does not prove tmux, queues, the scheduler or search indexing are healthy. Run application commands from the checkout as the normal application/deployment user, using the same environment as the failing process.

Examples below match commit [`b105320`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96). Use `php artisan list` and `php artisan help <command>` to check your installed version before applying instructions from another release.

## First checks

```bash
git rev-parse HEAD
php -v
composer check-platform-reqs --no-dev
php artisan about
php artisan migrate:status
php artisan schedule:list
php artisan horizon:status
php artisan tmux:health-check
php artisan redis:monitor --once
df -h
df -i
```

`php artisan --version` reports the Laravel version, not the NNTmux Git revision. `horizon:status` applies when you use Horizon. A plain `tmux:health-check` does not request a restart; `--require-session` additionally requires the exact configured session to exist, even if processing was intentionally stopped.

Review recent application logs in `storage/logs/` and the admin log viewer at `/admin/logs`. Depending on the logging channel, files may be dated (for example `laravel-YYYY-MM-DD.log`), rather than `laravel.log`.

Never share an unredacted `.env`, command output containing credentials, API tokens, session cookies or a database dump in an issue.

## Installation and dependencies

### Composer fails or an extension is missing

Confirm the active PHP CLI meets Composer's `^8.4` requirement and is the version you intended to install:

```bash
php --ini
php -m
composer --version
composer diagnose
composer check-platform-reqs --no-dev
```

Install missing extensions for that PHP version, then retry `composer install --no-dev --optimize-autoloader`. CLI and PHP-FPM can load different binaries and ini files; restart FPM after extension changes. See [Ubuntu Install Guide](Ubuntu-Install-guide) for the PHP 8.5 package example.

Do not use `--ignore-platform-reqs` to conceal an unsupported runtime, delete the lockfile, or substitute `composer update` for a deployment install. A registry/network error needs its specific cause investigated; clearing Composer's cache cannot fix every dependency error.

### Node engine warnings or frontend build failure

The full lockfile includes tooling with stricter requirements than Vite alone. Use Node 24.15+ within 24.x or 22.22.2+ within 22.x, with npm 10+, then:

```bash
node --version
npm --version
npm ci
npm run build
```

`npm run build` starts with `php artisan typescript:transform`; if it fails before Vite starts, inspect the PHP/application error rather than only changing Node. Install frontend devDependencies for a build. Recheck the browser after confirming `public/build/manifest.json` and the referenced assets exist.

### Fresh initialization is refused

`nntmux:deploy-init` requires an empty database, no success marker, a valid existing `APP_KEY`, usable configured storage, and valid initial administrator details. It can also fail when the search service is unavailable.

Read the exact error and inspect migration/search state. A previous failed initialization may already have created tables; the command deliberately refuses to overwrite them. Do not delete `_install/install.lock`, erase tables, or rerun the legacy installer as a shortcut. `nntmux:install` uses `migrate:fresh` and replaces the application key; it is destructive, not a repair step.

## Processing

### Headers arrive but releases do not appear

1. Check group enablement and `/admin/settings/ingestion`
2. Attach to the application session with `php artisan tmux:attach` and read the failing pane
3. Inspect `storage/logs/tmux/` and application processing/NZB creation logs
4. Check database load, free disk space and permission errors
5. Review the current processing configuration and release eligibility before manually rerunning work

For a controlled manual release-creation run, the current command is `php artisan multiprocessing:releases`; it creates, categorizes and deletes releases according to configuration, so coordinate it with running workers. It is not a read-only diagnostic. `nntmux:releases` and `nntmux:test-nntp` from old examples are not current commands.

### A post-processing pane looks idle

Additional-processing workers stream their child output even when `STREAM_FORK_OUTPUT=false`. Other post-processing types normally buffer output per batch; `STREAM_FORK_OUTPUT=true`, followed by applying config/restarting affected workers, enables their streamed output too. Distinguish output buffering from a dead process or a backlog that has no eligible releases. See the [runner implementation](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Runners/PostProcessRunner.php).

The tmux post-processing pipeline uses child processes, so a SQL `jobs` table count or Horizon's status alone does not describe it. See [Postprocessing](Postprocessing) for real aliases, typed thread settings, claim/retry behavior and targeted diagnostics, and [TV & Movie Processing](TV-Movie-Processing) for metadata matching. Do not use the nonexistent `nntmux:postprocess`, `nntmux:test-apis` or `tv:refresh-episodes` commands.

### Tmux session, socket or ownership problems

```bash
php artisan tmux:health-check
php artisan tmux:attach
```

Use the same Unix user and `TMUX_SOCKET_NAME` as the process that created the session. Plain `tmux attach` can target a different server when a named socket is configured.

Stop only NNTmux's intended session with `php artisan tmux:stop`, and inspect its exit status before restarting. If it was accidentally started as root, first identify that exact session and stop it under its owning account, then repair only the affected writable directories. Do not run `tmux kill-server` as a general repair: it can terminate unrelated sessions.

The scheduler can run `tmux:health-check --auto-restart`; use the application's stop command so its intentional stopped state is recorded. A stale monitor heartbeat is reported but a still-live pane is preserved by the health check.

### NNTP connection fails

Review `NNTP_SERVER`, `NNTP_PORT`, `NNTP_SSLENABLED`, credentials and connection limits privately. Also inspect the alternate settings if `USE_ALTERNATE_NNTP_SERVER=true`.

For a TLS provider endpoint, substitute its real hostname:

```bash
openssl s_client -connect news.provider.example:563 \
    -servername news.provider.example -verify_return_error </dev/null
```

This checks the TLS connection, not successful NNTP authentication or permission to retrieve an article. Review the NNTP status probe and processing logs for application-level failures. Keep certificate verification enabled; fix hostname, CA trust, server time or provider-side problems instead of disabling TLS checks.

The `/status` page and configured service probes can help. `php artisan nntmux:check-service-health` checks configured services but also updates uptime/incidents and may trigger notifications; it is not a read-only connectivity test.

## Queues, mail and the scheduler

### Email or API audit work remains queued

```bash
php artisan horizon:status
php artisan queue:failed
php artisan redis:monitor --once
```

Confirm `QUEUE_CONNECTION=redis` for Horizon and that it is consuming each required queue. Its default list is `api-audit,default`; branded mail defaults to `emails`, and incident mail defaults to `incidents`. Include those names in `HORIZON_QUEUES`, or intentionally configure mail to a queue that is consumed. `.env.example` uses `sync` until you change it.

There is no `queue:work --status` option. Check Supervisor/systemd (or the container service) and Horizon instead. Fix the underlying error before retrying a specific failed job, and consider duplicate side effects. Do not run `queue:retry all` or `queue:flush` as generic repairs; the latter deletes failure records rather than fixing waiting work.

See [Email Queue](Email-queue) and [Laravel Horizon](Laravel-Horizon) for lifecycle configuration. After configuration changes, recache config and restart supervised workers; a terminal command alone does not establish persistent supervision.

### Scheduled work is stale

```bash
php artisan schedule:list
crontab -l
```

For a manual install, check the scheduler user's PHP path, working directory, permissions and cron logs. For managed/container deployments, inspect the existing scheduler service instead of adding a second cron entry. Confirm the host clock/timezone and check application logs for task failures.

`php artisan schedule:run` executes due tasks, including mutating cleanup and health-check jobs; it is not merely a scheduler status command.

## Database

### Connection refused or authentication denied

For a native local MariaDB setup:

```bash
sudo systemctl status mariadb
mariadb --protocol=TCP -h 127.0.0.1 -u nntmux -p nntmux
```

Use the actual host/database/account from your configuration. `localhost` may select a socket, while `127.0.0.1` selects TCP. Ensure the database user's allowed host matches. Within Compose, `127.0.0.1` means the current container, not the database container; use the configured service hostname.

After editing `.env`, apply `php artisan config:clear` / `php artisan config:cache` and restart affected long-lived workers. Do not expose the database port publicly to work around local connectivity problems.

### Lock waits or deadlocks

Capture evidence before changing settings:

```sql
SHOW FULL PROCESSLIST;
SHOW ENGINE INNODB STATUS\G
```

Review transaction duration, worker concurrency, chunk sizing and the reported blocking query. [Database Tuning](Database-Tuning#table-locks-during-processing) explains the workload-specific `READ-COMMITTED` recommendation associated with issue #1874, its limitations and logging/durability considerations.

Raising `innodb_lock_wait_timeout` only permits longer waits. It does not resolve detected deadlocks or identify their cause. Do not indiscriminately kill database sessions; stopping a writer can force a large rollback and affect active indexing.

### Disk space or inode exhaustion

```bash
df -h
df -i
du -sh storage/*
```

Inspect database table sizes on the correct database server:

```sql
SELECT table_name,
       ROUND((data_length + index_length) / 1024 / 1024, 2) AS size_mb
FROM information_schema.tables
WHERE table_schema = DATABASE()
ORDER BY data_length + index_length DESC
LIMIT 20;
```

Check logs, NZB retention, covers, temporary extraction directories and database growth separately. Use the supported retention/cleanup controls for the affected data after verifying what will be removed. The old `nntmux:cleanup --days=180` and `nntmux:cleanup-binaries` examples are not current commands.

Do not begin a large `OPTIMIZE TABLE` or migration when the data volume is full: a table rebuild may need substantial additional space and can block work. `nntmux:optimize-tables` checks tables and only calls `OPTIMIZE TABLE` when `CHECK TABLE` is non-OK; it is not an unconditional space-reclamation command.

For Pulse growth, inspect the Pulse tables and `config/pulse.php` retention. `PULSE_ENABLED=false` stops recording after config/worker refresh but does not remove existing data. Confirm available Pulse cleanup commands with `php artisan list pulse` and review their help before deleting monitoring history.

### Guarded migrations

For upgrades that include a releases-table normalization or collections/binaries/parts rewrite, read the migration and its preflight output before executing it:

```bash
php artisan releases:optimize-preflight
php artisan cbp:optimize-storage
```

The first is a read-only report; the second is dry-run unless `--execute` is supplied. Both can scan large tables. Stop processing and other writers, verify a restorable backup and reserve rebuild space before an execution window. Do not casually enable `RELEASES_OPTIMIZE_SKIP_PREFLIGHT`, `RELEASES_OPTIMIZE_SKIP_FREE_SPACE_CHECK` or `CBP_STORAGE_MIGRATION_EXECUTE` to bypass safety checks. See [Maintenance Mode](Maintenance-mode).

## Web and API

### HTTP 500

Read the latest application log, then Nginx/Apache and PHP-FPM logs. Common causes include missing dependencies, incorrect cached config, database/Redis errors, missing writable directories and failed migrations.

If configuration is stale, use the focused commands:

```bash
php artisan config:clear
php artisan config:cache
php artisan view:clear
```

Refresh `php artisan route:cache` after route changes. `optimize:clear` also clears application cache data, so use it deliberately rather than as an unexplained cure-all.

**Do not regenerate `APP_KEY` on an existing installation to fix a 500.** Restore the correct key from secure deployment configuration/backups and investigate the actual error. Keep `APP_DEBUG=false` on a publicly accessible production site.

### HTTP 502 or PHP timeouts

For the PHP 8.5/Nginx example:

```bash
sudo systemctl status php8.5-fpm nginx
sudo journalctl -u php8.5-fpm -n 100 --no-pager
sudo nginx -t
```

Check that `fastcgi_pass` points to the actual pool socket and that its ownership permits the web server to connect. Investigate saturated workers, database/search/Redis latency and memory pressure before merely raising timeouts. Adjust the service/version names for your installation.

### Slow pages, Redis outage or unexpected session loss

Use the `/status` page, admin monitoring, slow-query evidence and `redis:monitor --once`. Current cache configuration is `CACHE_STORE`, not `CACHE_DRIVER`.

`failover_redis_file` and `REDIS_FAST_DEGRADE` can keep some web requests working with file-backed cache/sessions while Redis is unreachable. They do not drain Redis queues or preserve identical sessions across backends. A reachable TCP port does not establish correct Redis credentials. Restore the underlying service and verify workers afterward.

### Assets or covers are missing

Check `public/build/manifest.json`, requested asset URLs, `APP_URL`/`ASSET_URL`, and build output. Rebuild from the lockfile after correcting the cause. Do not expose the repository or private storage as a workaround.

Check `COVERS_PATH` and the actual files. The cover controller checks `storage/covers` and `public/covers` for supported image names/formats. The manual guide uses `storage/covers`; an old `/covers` alias or a stale absolute path may point elsewhere.

### API requests fail after an update

Check [API v2](NNTmux-API-version-2) for exact endpoints, `api_token`, current request types, quotas and response fields. Refresh the route cache after deploying changed routes. `GET /api/v2/capabilities` is public; other endpoint authentication/quota behavior varies by route.

If using HTTP `QUERY`, check that every proxy allows the method and forwards its JSON body. The app and bundled web-server policies have separate size/type/length checks. Do not convert a read request to an upload endpoint to work around a proxy restriction.

## Search and metadata

Use [Search Engines](Search-Engines) for verified diagnostic, reconciliation and population commands. Check the selected `SEARCH_DRIVER`, service connection and correct index names before rebuilding. Avoid destructive index recreation as a first step.

Use [TV & Movie Processing](TV-Movie-Processing) and [Postprocessing](Postprocessing) for exact provider configuration and bounded reprocessing. Database rows and search indexes can have separate update paths, so diagnose each relevant layer.

## Permissions and log locations

Keep code owned by the deployment user and grant the web/worker identities access only to required writable directories. Inspect ownership with `ls -ld storage bootstrap/cache` and the configured NZB/cover/temp paths. Follow the targeted permissions example in [Ubuntu Install Guide](Ubuntu-Install-guide). Do not recursively make the repository world-writable or executable.

| Component | Where to inspect |
|---|---|
| Application and processing | `storage/logs/`, including dated files and dedicated channels |
| Tmux pane logs | `storage/logs/tmux/` when pane logging is enabled |
| Admin log viewer | `/admin/logs` |
| Nginx/Apache | Configured files under `/var/log/nginx/` or `/var/log/apache2/`, or service/container logs |
| PHP-FPM | The active pool/service's configured error log or system journal |
| Database / search / Redis | Their configured logs or service/container logs |

The old `misc/update/tmux/logs/` path does not describe the current tmux service.

## Getting help

Search [GitHub Issues](https://github.com/NNTmux/newznab-tmux/issues) or [Discussions](https://github.com/NNTmux/newznab-tmux/discussions) first. Include the NNTmux Git commit, PHP/database versions, deployment method, exact command/request, expected/actual results and relevant redacted logs. State whether a step was merely inspected, actually executed or verified successful.

## Sources

[Commands](https://github.com/NNTmux/newznab-tmux/tree/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands), [tmux config](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/tmux.php), [Horizon config](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/horizon.php), [mail config](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/mail.php), [Redis degradation middleware](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Middleware/DegradeWhenRedisUnreachable.php), [logging config](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/logging.php), and [scheduler](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/console.php).
