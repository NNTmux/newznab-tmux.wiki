# Prometheus and Grafana monitoring

> Reviewed against [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 11 October 2026. This documents merged code at that revision; check your installed revision before copying commands.

Monitoring is optional (`MONITORING_ENABLED=false` by default). NNTmux provides Prometheus/Grafana configuration for Ubuntu hosts and Sail, with host/service exporters and application metrics sent to a Pushgateway. The existing admin system metrics and Laravel Horizon serve different purposes.

## Installation

Complete the NNTmux installation first. On a supported Ubuntu host (the installer recognizes 22.04 and 24.04), run:

```bash
php artisan monitoring:install
```

This detects existing components and prints the privileged installer command. Review that command and its `--help`/`--dry-run` output before applying it; it installs/configures services and reverse-proxy access. `--web-server=nginx` or `--web-server=apache` can select the web server. `--run` asks the Artisan command to run the privileged installer directly.

For Sail:

```bash
php artisan monitoring:install --sail
make build
make up
./sail artisan config:clear
```

The Sail setup writes monitoring configuration and key material. The Makefile adds `docker-compose.monitoring.yml` when monitoring is enabled and the Grafana key exists. Keep the generated private key private and persistent. Do not copy a host private key into public repositories or wiki pages.

Use the [checked-in installation guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/monitoring/README.md) and [installer options](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/scripts/install-monitoring.sh) for version pinning, existing-exporter detection and site-specific paths. Ansible and container deployments should use their own supported configuration paths, not mix host and container service assumptions.

## Application metrics require the scheduler

`monitoring:export-metrics` runs every minute while monitoring is enabled. It pushes metrics to `MONITORING_PUSHGATEWAY_URL` (host default `http://127.0.0.1:9091`). On a host, install one scheduler entry as the application user, for example:

```cron
* * * * * cd /var/www/nntmux && /usr/bin/php artisan schedule:run >> /var/www/nntmux/storage/logs/scheduler.log 2>&1
```

Replace the paths and configure log rotation. Do not add duplicate cron entries where the deployment already supplies a scheduler. Inspect the active schedule with `php artisan schedule:list`.

Processing counts come from the tmux monitor's snapshot, with a 900-second cache TTL. They can become stale when the monitor stops even while Prometheus and the exporters remain healthy. Check the dashboard's tmux statistics age before interpreting an unchanged backlog as no work.

Diagnostics:

```bash
php artisan monitoring:export-metrics --print
php artisan monitoring:export-metrics
php artisan schedule:list
php artisan tmux:health-check
```

The first command prints metrics; the second pushes them when enabled. Exported metrics contain operational details, so do not expose them publicly.

## Dashboards and access

Grafana is served at `/grafana/`; host Grafana listens on loopback and Sail does not publish its port. Keep Prometheus, Pushgateway, exporters and Grafana on private interfaces/networks.

- Nginx/Sail `GRAFANA_AUTH=proxy` uses an internal `auth_request` to check the NNTmux admin session and 2FA for dashboard requests, then supplies an RS256 JWT header. Static Grafana public assets are exempt from the session check.
- Apache (or the supported fallback) uses `GRAFANA_AUTH=cookie`. An HttpOnly, SameSite=Strict cookie carries the signed token and the proxy copies it to the header. An issued token remains usable until expiry even after logout; the default `GRAFANA_JWT_TTL` is 300 seconds, with a minimum of 60.
- The proxy must overwrite client-supplied `X-JWT-Assertion`; token login through URLs is disabled. Do not reintroduce query-string tokens.
- NNTmux admin users enter Grafana with the Viewer role. Do not enable anonymous access as an embedding workaround.

For changed monitoring/proxy configuration, rerun the appropriate installer and reload the affected services; deploying PHP code alone does not update a host's web-server configuration.

## Maintenance

Dashboard definitions are provisioned from the repository. Preserve dashboard UIDs, panel IDs and datasource UID `nntmux-prometheus` when modifying them, because admin embeds reference them. The host installer holds the Grafana package; plan security updates explicitly using its `--grafana-version` option and review compatibility.

The service dashboards cover MariaDB, Redis and the selected search engine. Manticore metrics use its `/metrics` endpoint via Buddy; Elasticsearch uses an exporter. Reused exporters are not automatically reconfigured by the host installer, so inspect their existing bind addresses and credential handling.

Sources: [monitoring configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/monitoring.php), [scheduler](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/console.php), [installer command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InstallMonitoring.php), [deployment guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/monitoring/README.md).
