To deploy a static site exported with `next export` onto GitHub Pages, you'll need to add an empty file called `.nojekyll` to your `out` directory.

This is because GitHub Pages will by default ignore any files and folders prefixed by an underscore (like `_next`), as documented here: https://github.com/blog/572-bypassing-jekyll-on-github-pages

If your github page is not profile or organization one (than the url will look like this `https://{username}.github.com/{reponame}`) than you need to set `assetPrefix` in `next.config.js` to the name of repository like this:
```
module.exports = {
  // some configuration
  assetPrefix: isProduction ? '/{reponame}' : '',
  // another configuration
}
```
But you also want to alter the links urls, because otherwise it will lead to 404, see this discussion: https://github.com/zeit/next.js/issues/3335

For more info on pushing to a `gh-pages` branch with a certain directory (like the default `out` directory), see here: https://gist.github.com/cobyism/4730490