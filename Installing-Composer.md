# Installing Composer

NNTmux uses Composer 2 and the dependencies in `composer.lock`. Install a supported PHP CLI first: the current application requires PHP **8.4 or newer within PHP 8.x**; the native deployment targets PHP 8.5. Check that `php -v` and PHP-FPM use compatible versions.

## Install Composer safely

Use [Composer's official installation instructions](https://getcomposer.org/download/) or its [programmatic installer verification procedure](https://getcomposer.org/doc/faqs/how-to-install-composer-programmatically.md). Do not make `/var/www` world-writable or pipe an unverified installer directly into PHP.

This Bash example downloads into a private temporary directory, checks the current SHA-384 signature, then installs the executable globally:

```bash
(
    set -eu
    workdir=$(mktemp -d)
    trap 'rm -rf -- "$workdir"' EXIT
    cd "$workdir"
    curl -fsSLo composer-setup.php https://getcomposer.org/installer
    expected=$(curl -fsSL https://composer.github.io/installer.sig)
    actual=$(php -r "echo hash_file('sha384', 'composer-setup.php');")
    test -n "$expected" && test "$expected" = "$actual" || {
        echo 'Composer installer verification failed' >&2
        exit 1
    }
    php composer-setup.php --2 --filename=composer
    sudo install -m 0755 composer /usr/local/bin/composer
)
composer --version
```

Only the final copy needs elevated privileges. Run Composer in the project as the deployment user, not root.

## Install NNTmux dependencies

After cloning the repository and configuring `.env`, from the project root:

```bash
composer install --no-dev --optimize-autoloader
composer check-platform-reqs --no-dev
```

Use `composer install` to reproduce the committed lockfile. `composer update` resolves new dependency versions and is not an interchangeable deployment step. Do not work around an incompatible PHP version or missing extensions with `--ignore-platform-reqs`.

For development, omit `--no-dev`. Frontend dependencies are separate: use a compatible Node.js/npm installation, then `npm ci` and `npm run build`; see the [Ubuntu Install Guide](Ubuntu-Install-guide).

## Selecting an application version

```bash
git clone https://github.com/NNTmux/newznab-tmux.git nntmux
cd nntmux
git fetch --tags
```

Choose a reviewed branch, release tag or commit from the [repository](https://github.com/NNTmux/newznab-tmux). A checkout at a tag/commit is detached and will not track branch updates automatically. Do not copy old example tag numbers as a current stable recommendation.

For an existing installation, back up the database, `.env` (especially `APP_KEY`), NZBs and other persistent files before changing versions. Follow the [maintenance procedure](Maintenance-mode); never use the destructive `nntmux:install` command as an upgrade step.

## Sources

Checked against [`composer.json`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/composer.json), [`composer.lock`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/composer.lock) and the [installation command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InstallNntmux.php).
