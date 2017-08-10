NNTmux maintenence mode
============
>Here are explained steps to have your indexer in maintenance mode

### Entering maintenance mode:
>To have your indexer in maintenance mode:

`php tmux down`

Your indexer will now display maintenance page and send 503 (service unavailable) http header.

### Exit maintenance mode
>To have your indexer exit maintenance mode:

`php tmux up`

Your indexer will be back into normal operation mode.