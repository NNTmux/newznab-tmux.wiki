# Laravel Horizon and Redis queues

> Reviewed against [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 11 October 2026. This documents merged code at that revision; check your installed revision before copying commands.

Horizon supervises Laravel jobs on Redis queues and provides the `/horizon` dashboard. It does not replace tmux's NNTP ingestion and postprocessing children. The dashboard uses `web`, `auth`, `role:Admin` and `2fa` middleware.

## Queue configuration

The example environment defaults to `QUEUE_CONNECTION=sync`: jobs using the default connection execute inline. Select Redis when you want those jobs handled asynchronously:

```dotenv
QUEUE_CONNECTION=redis
HORIZON_QUEUES=api-audit,default,emails,incidents
```

`HORIZON_QUEUES` defaults to `api-audit,default`. Mail defaults to `MAIL_QUEUE=emails` and `MAIL_INCIDENT_QUEUE=incidents`; include those queues if you use the default mail routing, or deliberately configure the mail queue names to match queues you consume. API audit configuration has its own connection/queue settings; inspect `config/nntmux.php` rather than assuming all jobs follow `QUEUE_CONNECTION`.

The checked-in Horizon supervisor uses Redis, automatic balancing, a 60-second job timeout and one attempt. Production allows up to 10 processes; local allows up to 3. Review job-specific timeout/retry settings and the Redis queue's `retry_after` before increasing timeouts: a job must not become available for another worker while it is still running.

## Host process supervision

Use one supervisor-managed Horizon master for the installation, not eight duplicate masters. Example `/etc/supervisor/conf.d/nntmux-horizon.conf` (replace paths and the service user):

```ini
[program:nntmux-horizon]
process_name=%(program_name)s
command=/usr/bin/php /var/www/nntmux/artisan horizon
directory=/var/www/nntmux
user=nntmux
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/var/www/nntmux/storage/logs/horizon.log
stopwaitsecs=3600
stopasgroup=true
killasgroup=true
```

Allow enough shutdown time for the longest legitimate job. Ensure the selected PHP binary has the project's extensions and the service user can read `.env` and write application storage.

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status nntmux-horizon
```

The supplied PHP 8.5 Sail image already starts Horizon under Supervisor. Do not also start a host Horizon process unintentionally against the same queues.

## Deployments and diagnostics

After deploying code/configuration, rebuild any config cache you use, then terminate Horizon gracefully so its process supervisor starts the new code:

```bash
php artisan config:cache
php artisan horizon:terminate
php artisan horizon:status
php artisan queue:failed
```

`horizon:terminate` relies on an external supervisor to restart it. A manually launched process must be started again manually. For ordinary `queue:work` workers, use `queue:restart` instead. Do not use `queue:flush` as a troubleshooting shortcut: it deletes failed-job records.

Check that the intended queue names appear in Horizon and that waiting jobs are consumed. The Laravel scheduler is a separate process and must also run; see [Monitoring](Monitoring).

Sources: [Horizon configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/horizon.php), [mail queue routing](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/mail.php), [API audit configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/nntmux.php), [Sail supervision](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/8.5/supervisord.conf).
