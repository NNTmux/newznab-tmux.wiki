# IRC Pre channels

> Reviewed against [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 11 October 2026. This documents merged code at that revision; check your installed revision before copying commands.

The optional IRC scraper imports release announcements into PreDB for naming and matching. Configure it only for networks/channels where you are permitted to run it. The shipped server/channel defaults are configuration defaults, not a guarantee that a third-party network or channel is currently available.

## Configuration

The implementation reads these environment variables through `config/irc_settings.php`:

```dotenv
SCRAPE_IRC_USERNAME=YourUniqueNickname
SCRAPE_IRC_SERVER=irc.synirc.net
SCRAPE_IRC_PORT=6667
SCRAPE_IRC_TLS=false
SCRAPE_IRC_PASSWORD=
```

The same username is used for nickname, real name and IRC username. Use a unique permitted name. The optional password is for the server/bouncer connection, not a general promise of NickServ authentication. For TLS, set `SCRAPE_IRC_TLS=true` and the network's documented TLS port together; confirm the network's current connection requirements.

The default channel map in `config/irc_settings.php` contains `#PreNNTmux` with no channel password. Channel maps, source ignores and category/title ignore expressions are configured in that file. The current code does not read `SCRAPE_IRC_ENABLED`, `SCRAPE_IRC_CHANNELS` or `SCRAPE_IRC_REALNAME`; setting those names in `.env` has no effect.

Maintain local configuration changes deliberately across upgrades and refresh Laravel's configuration cache if used. Do not commit private channel or bouncer passwords.

## Run the scraper

```bash
php artisan irc:scrape
```

For diagnostics, `php artisan irc:scrape --debug` prints socket traffic. Treat that output as sensitive: it can contain connection credentials or private feed content. Avoid publishing it unredacted.

Tmux can manage the scraper when the typed tmux setting `run_ircscraper` is enabled and the selected layout includes the scraper pane. Configure it through the tmux admin settings. Do not start a second standalone scraper with the same identity at the same time.

For a separate service, use a process manager with the application user, project working directory and command `/usr/bin/php /var/www/nntmux/artisan irc:scrape`. Set sensible restart delays and respect server rate limits.

## PreDB and search

PreDB matching depends on the configured search/indexing workflow. Keep the PreDB index populated and synchronized as described in [Search Engines](Search-Engines). Historical names such as `predbft` refer to the matching workflow; they are not instructions to add MySQL FULLTEXT indexes.

Check [Console Commands](Console-Commands) and `php artisan help <command>` before running imports or matching jobs. Old wiki examples `nntmux:irc`, `nntmux:irc-test`, `nntmux:import-pre-logs` and `nntmux:import-predb` do not describe the current scraper command.

Sources: [IRC configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/irc_settings.php), [scraper command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/IrcScraperCommand.php), [tmux runner](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Tmux/TmuxTaskRunner.php).
