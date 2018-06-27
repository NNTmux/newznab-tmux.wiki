NNTmux maintenence mode
============
>Here are explained steps to have your indexer in maintenance mode

### Entering maintenance mode:
>To have your indexer in maintenance mode:

`php artisan down`

Your indexer will now display maintenance page and send 503 (service unavailable) http header.

### Exit maintenance mode
>To have your indexer exit maintenance mode:

`php artisan up`

Your indexer will be back into normal operation mode.