To deploy a static site exported with `next export` onto GitHub Pages, you'll need to add an empty file called `.nojekyll` to your `out` directory.

This is because GitHub Pages will by default ignore any files and folders prefixed by an underscore (like `_next`), as documented here: https://github.com/blog/572-bypassing-jekyll-on-github-pages

For more info on pushing to a `gh-pages` branch with a certain directory (like the default `out` directory), see here: https://gist.github.com/cobyism/4730490