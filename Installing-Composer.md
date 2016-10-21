Now it is time to [install Composer](https://getcomposer.org/doc/00-intro.md#downloading-the-composer-executable "Composer web site").  
We recommend the global method, as we do not provide the composer.phar file in our repo.  
 	**NOTE** Commands below assume you followed the getComposer site's instructions and renamed composer.phar to composer.

Then you are ready to download NNTmux:

`cd /var/www/`

`git clone https://github.com/NNTmux/newznab-tmux.git NNTmux`

If you want to be on stable branch:

`git checkout 0.x`

or on dev:

`git checkout dev`

Now you are ready to install requirements:

`composer install`
