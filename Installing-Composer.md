Now it is time to [install Composer](https://getcomposer.org/doc/00-intro.md#downloading-the-composer-executable "Composer web site").  
We recommend the global method, as we do not provide the composer.phar file in our repo.  
 	**NOTE** Commands below assume you followed the getComposer site's instructions and renamed composer.phar to composer.

Either:  
  1) If you will not be working on the code (most people), run this command:  
```bash
	composer create-project --no-dev --keep-vcs --prefer-source nntmux/newznab-tmux NNTmux  
```
This will install the latest _stable_ branch of the project.  
or:  
  2) Run:
```bash
	composer create-project --stability dev --keep-vcs --prefer-source nntmux/newznab-tmux NNTmux
```
This installs the **_development_** branch at the latest commit.