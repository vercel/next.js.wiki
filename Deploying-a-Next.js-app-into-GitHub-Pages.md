To deploy a static site exported with `next export` onto GitHub Pages, you'll need to add an empty file called `.nojekyll` to your `out` directory.

This is because GitHub Pages will by default ignore any files and folders prefixed by an underscore (like `_next`), as documented here: https://github.com/blog/572-bypassing-jekyll-on-github-pages

If your github page is a "Project Pages site" (rather than a "User and Organization Pages site"), you will need to perform the following step.  (You know it's a "Project Pages site" if your URL looks like `https://{username}.github.com/{reponame}`.  See [this description](https://help.github.com/articles/user-organization-and-project-pages/) for information about Project vs User & Organization Pages).

The extra step is to set `assetPrefix` in `next.config.js` to the name of repository like this:
```
module.exports = {
  // some configuration
  assetPrefix: isProduction ? '/{reponame}' : '',
  // another configuration
}
```
But you also want to alter the links urls, because otherwise it will lead to 404, see this discussion: https://github.com/zeit/next.js/issues/3335

For more info on pushing to a `gh-pages` branch with a certain directory (like the default `out` directory), see here: https://gist.github.com/cobyism/4730490