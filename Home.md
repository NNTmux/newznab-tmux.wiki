# NNTmux Wiki

> Reviewed against [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 11 October 2026. This documents merged code at that revision; check your installed revision before copying commands.

NNTmux is a Laravel 13 Usenet indexer. It collects NNTP headers, creates NZBs and releases, enriches them with file and media information and provider metadata, and serves searchable results through the website and APIs.

## Start here

- [Ubuntu installation](Ubuntu-Install-guide): dependencies, fresh setup, deployment and upgrades
- [Installing Composer](Installing-Composer): dependency installation from the lockfile
- [Configuration](Configuration): environment variables and typed admin settings
- [Console commands](Console-Commands): verified command names, arguments and safety warnings
- [Database tuning](Database-Tuning): sizing, locking, backups and transaction isolation

**Existing installations:** back up the database, NZBs, application key and persistent files before upgrading. Do not run `nntmux:install` as an upgrade command: it uses `migrate:fresh --seed` and generates a new application key. Follow the upgrade steps in the installation guide.

## Current runtime requirements

| Component | Current code requirement or deployment guidance |
|---|---|
| PHP | Composer requires `^8.4`; the supplied PHP 8.5 container is another supported project deployment path. Install the extensions listed in `composer.json` for both CLI and PHP-FPM. |
| Framework | Laravel `^13.0` |
| Database | MariaDB or MySQL with InnoDB and support for `FOR UPDATE SKIP LOCKED`; use a supported server release. See the installation and database guides. |
| Composer | Composer 2; install the committed lockfile rather than updating dependencies during routine deployment. |
| Node.js | Match the committed npm lockfile. Node 24.15+ within the 24.x line satisfies the current build and development-tool requirements; npm 10+ is required by the dependency-update tool. |
| Search | ManticoreSearch (default) or Elasticsearch; see engine-specific versions and limitations below. |
| Background services | Redis, tmux and a working Laravel scheduler; Horizon if using Redis queues. |
| Media tools | FFmpeg/FFprobe, MediaInfo and archive tools as needed by enabled postprocessing features. |

Size memory and disk for database/index size, article retention and worker concurrency. Manticore/Elasticsearch, Redis, PHP workers and media tools share the machine's resources; a database-only RAM recipe is not a full-server sizing plan.

Sources: [PHP dependencies](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/composer.json), [npm dependencies](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/package.json), [npm lockfile](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/package-lock.json).

## Search engines

[Search Engines](Search-Engines) covers `SEARCH_DRIVER`, Manticore and Elasticsearch connections, index creation/population, repair and reconciliation, and safe rebuild procedures.

Search indexes are derived from database records. Keep application migrations and engine schemas in sync. Do not add SQL FULLTEXT indexes as a substitute for the supported search engine. Some operations and auxiliary indexes remain Manticore-specific even when Elasticsearch is selected.

## Processing and enrichment

- [Postprocessing](Postprocessing): tmux worker types, additional/NFO processing, archive inspection, delayed retry, books/music/games, previews and resource budgets
- [TV and movie processing](TV-Movie-Processing): provider setup and targeted metadata recovery
- [RapidYenc](RapidYenc): optional native yEnc decoding and PHP fallback
- [IRC Pre channels](IRC-Pre-Channels): optional PreDB feed ingestion

The latest preview pipeline can use PAR2 file mapping, stored archive media and a main-video fallback. These are bounded preview operations, not a promise to download or extract a complete release. See the postprocessing guide before changing byte, timeout or concurrency limits.

Basic processing controls, from the project directory as the processing user:

```bash
php artisan tmux:start
php artisan tmux:attach
php artisan tmux:stop
```

## APIs

- [API v1](NNTmux-API-version-1): Newznab-compatible functions, XML/JSON, GET and existing POST support
- [API v2](NNTmux-API-version-2): JSON endpoints, filters, pagination, NZB download and upload
- [HTTP QUERY](HTTP-QUERY): the read-only JSON request method supported alongside the existing API methods, with examples and reverse-proxy requirements

## Operations

- [Monitoring](Monitoring): Prometheus, Grafana, exporter setup and access controls
- [Laravel Horizon](Laravel-Horizon): Redis queue workers and deployment restarts
- [Email queue](Email-queue): mail delivery and queue names
- [Maintenance mode](Maintenance-mode): web maintenance versus stopping background processing
- [Troubleshooting](Troubleshooting): checks before resets or destructive recovery

## Help and project links

- [Repository](https://github.com/NNTmux/newznab-tmux)
- [GitHub issues](https://github.com/NNTmux/newznab-tmux/issues)
- [GitHub discussions](https://github.com/NNTmux/newznab-tmux/discussions)
- [Discord](https://discord.gg/GjgGSzkrjh)
- [Packagist](https://packagist.org/packages/nntmux/newznab-tmux)

When reporting a problem, include the NNTmux commit, PHP/database/search versions, relevant command and redacted error. Never include API keys, NNTP credentials, `.env` contents or authentication tokens.
