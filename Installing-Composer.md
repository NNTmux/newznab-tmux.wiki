Now it is time to [install Composer](https://getcomposer.org/doc/00-intro.md#downloading-the-composer-executable "Composer web site").  
We recommend the global method, as we do not provide the composer.phar file in our repo.  
 	**NOTE** Commands below assume you followed the getComposer site's instructions and renamed composer.phar to composer.

You can use the following commands to install composer globally:

>>`cd /var/www`

>>`sudo chmod 777 .`

>>`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`

>>`php -r 'if (hash_file("SHA384", "composer-setup.php") === preg_filter("#^.*?<pre>|</pre>.*$#s", "", file_get_contents("https://composer.github.io/pubkeys.html"))) { echo "Installer verified"; } else { echo "Installer corrupt"; unlink("composer-setup.php"); } echo PHP_EOL;'`

>>`sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer`

>>`php -r "unlink('composer-setup.php');"`

>>`composer -V`

You are now ready to download NNTmux using git:

`git clone https://github.com/NNTmux/newznab-tmux.git NNTmux`

`cd /var/www/NNTmux`

If you want to be on stable release, you should do:

`git fetch --all --tags --prune`

`git checkout master`

or 

`git checkout {tag}`

where tag is the release version you want to checkout, ie:

`git checkout v1.0.9`

Be aware that your version would be in detached state, so you will not receive any updates untill you switch to another branch and pull changes and checkout the new version

Or if you want to be on dev:

`git checkout dev`