# Email delivery and queues

> Reviewed against [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 11 October 2026. This documents merged code at that revision; check your installed revision before copying commands.

Configure a working mail transport before troubleshooting queue workers. The SMTP keys are:

```dotenv
MAIL_MAILER=smtp
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_ENCRYPTION=tls
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_FROM_ADDRESS=indexer@example.com
MAIL_FROM_NAME="NNTmux"
```

Use your provider's required port/encryption settings. Enter credentials only in protected deployment configuration; do not commit them or paste them in logs or support requests. `MAIL_MAILER=log` writes mail to logs rather than delivering it and may record sensitive message contents.

## Asynchronous delivery

The application example defaults to `QUEUE_CONNECTION=sync`. For Redis workers with Horizon:

```dotenv
QUEUE_CONNECTION=redis
MAIL_QUEUE=emails
MAIL_INCIDENT_QUEUE=incidents
HORIZON_QUEUES=api-audit,default,emails,incidents
```

The default Horizon list only includes `api-audit,default`. Setting `QUEUE_CONNECTION=redis` alone does not add `emails` or `incidents` to that list. Either consume the mail queues or change their configured names to queues that are consumed. Retain `api-audit` if using that audit queue.

See [Laravel Horizon](Laravel-Horizon) for process supervision and graceful restarts. If using ordinary queue workers instead, a dedicated worker can consume `emails,incidents`; supervise it and choose retry/timeout policies appropriate for your mail provider. Do not accidentally run multiple competing process managers for the same worker.

After configuration changes, refresh the config cache if used and restart long-running workers. Inspect failed jobs before retrying: mail may have been accepted by the SMTP server even when a worker failed afterward, so retries can duplicate delivery.

## Check delivery

1. Confirm the chosen mailer, sender, TLS settings and provider credentials locally without sharing secrets.
2. Confirm the job's connection and queue are consumed.
3. Inspect application logs, the Horizon dashboard and `php artisan queue:failed`.
4. Check provider delivery/bounce logs and recipient spam folders.

`php artisan mail:preview` renders local previews under `storage/app/mail-previews`; it does not prove SMTP delivery. Preview files may contain example message content; do not publish the directory as a web root.

Optional branding keys include `MAIL_BRAND_LOGO_URL` and `MAIL_SUBJECT_PREFIX`.

Sources: [mail configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/mail.php), [Horizon configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/horizon.php), [mail preview command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/MailPreview.php).
