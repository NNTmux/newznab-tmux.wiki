## Customize the appearance of your NNTmux instance
_with Laravel Mix and custom CSS_

***

1. Install npm and node.js on your system (_you are on your own here - if you do not know how to do this you may be in over your head_)

2. `cd /usr/local/www/NNTmux` (_this location may vary depending on your OS and/or distro_)

3. Install Mix: `npm install`

4. Edit your site's css in `NNTmux/resources/assets/css/custom.css` using the editor of your choice.

5. Run Mix: `npm run prod`

***

That's it! All Mix tasks from webpack.mix.js are run and minified ouput is placed in `NNTmux/public`

_NB - You may need to clear your web browser cache to see the changes you made._





