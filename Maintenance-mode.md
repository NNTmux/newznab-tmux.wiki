# Maintenance mode and safe upgrades

> Reviewed against [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 11 October 2026. This documents merged code at that revision; check your installed revision before copying commands.

From the project directory:

```bash
php artisan down
# Perform the planned maintenance.
php artisan up
```

Laravel maintenance mode returns a maintenance response for normal web requests. It is not a substitute for stopping tmux, separate command-line imports or other database writers. Some workers and scheduled tasks have their own maintenance-mode behavior.

## Before database or search maintenance

- Back up the database, NZB storage, persistent application files and `.env`/`APP_KEY`; protect secrets in backups and test restoration separately.
- Record the current code revision and configuration.
- Stop tmux using `php artisan tmux:stop` and pause other writers relevant to the operation.
- Pause scheduled jobs that can write to the data being maintained. The scheduled `tmux:health-check --auto-restart` respects the intentional-stop state recorded by `tmux:stop`; manually killing a session without clearing its running state can instead trigger a restart. Keep other process managers or external restart automation paused as appropriate.
- Stop the process supervisor when Horizon must stay stopped; `horizon:terminate` alone normally causes a supervised restart.

For an ordinary upgrade, install the chosen revision's locked dependencies, apply `php artisan migrate --force`, rebuild assets, refresh configuration/routes as needed and restart long-running processes. Follow [Ubuntu installation](Ubuntu-Install-guide) for the full sequence. Never regenerate `APP_KEY` for a normal upgrade.

**Do not run `nntmux:install`, `migrate:fresh`, `nntmux:reset-db` or a search-index drop as routine upgrade steps.** They have different, potentially destructive purposes. Search schema changes may require a deliberate rebuild; see [Search Engines](Search-Engines) first.

## Restore service

Start the process supervisors and tmux that you intentionally stopped, restore the scheduler, then take the application out of maintenance mode. Check the website/API, worker status, logs and search results before treating the deployment as complete. Keep rollback plans consistent with applied database migrations; rolling back PHP code alone may not roll back schema changes.

Sources: [scheduler](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/console.php), [installation command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InstallNntmux.php), [tmux stop](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TmuxStop.php), [tmux health check](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TmuxHealthCheck.php). Related: [Troubleshooting](Troubleshooting), [Laravel Horizon](Laravel-Horizon).
