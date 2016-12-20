# Next.js 2.0.0

This document describes the public roadmap to **Next.js 2.0.0**.

Our intention after 2.0.0 is to mostly **freeze the external API** and focus on improving:
- Performance: fast builds, instant hot-reloading (lazy compilation)
- Error handling: clear errors, source maps, stack traces
- Documentation and examples

## Custom Babel and WebPack (next.config.js)

By defining a `next.config.js` you'll be able to override webpack and babel at runtime:

```js
module.exports = {
  webpack (cfg) {
    return { ...cfg, { your: 'extension' } }
  } 
}
```

## Custom CSS solutions (custom Document)

Issue tracking this: [#251](https://github.com/zeit/next.js/issues/251)

Instead of shipping a built-in CSS solution, we're giving you the ability to **use any that you want**.

Right now, pages get automatically wrapped in a `<Document />` tag that _flushes_ the `<head>` and `<style>` tags. Moving forward, you'll have the ability to define `pages/_document.js` and from there configure the CSS library of your choosing:

- [Glamor](https://github.com/threepointone/glamor)
- [styled-components](https://github.com/styled-components/styled-components)
- Aphrodite

We will be deprecating `next/css` in favor of the [styled-jsx](https://github.com/zeit/styled-jsx) transformation, because it solely relies on existing CSS knowledge:

```js
export default () => (
  <div>
    <p>My content here</p>
    <style jsx>{`
      p {
        color: red
      }
    `}</style>
  </div>
)
```

This solution offers the smallest possible footprint (around 500 bytes) and is the closest to the ideal of what the web platform / shadow DOM can offer.

Then, if you want to use glamor or others, you'll be able to directly include them in your pages:

```js
import css from glamor
```

and install the dependencies yourself, at the specific versions you want. We will help with documenting how to use Next.js with all the mainstream CSS-in-JS approaches.

<em>Note: you can simply migrate to glamor moving forward by doing a webpack alias from `next/css` to `glamor` :)</em>

## Custom server runtime

Instead of running `next start`, you might want to run `node server` instead, and start Next.js 100% programmatically.

Here's [an example](https://github.com/zeit/next.js/pull/352) of setting up Express and a custom route `/a` that goes to `./pages/b`:

```js
const express = require('express')
const next = require('next')
const accepts = require('accepts')
const app = next('.', { dev: true })
const handle = app.getRequestHandler()

app.prepare()
.then(() => {
  const server = express()

  server.use((req, res, next) => {
    const accept = accepts(req)
    const type = accept.type(['json', 'html'])
    if (type === 'json') {
      return handle(req, res)
    }
    next()
  })

  server.get('/a', (req, res) => {
    return app.render(req, res, '/b', req.query)
  })

  server.get('*', (req, res) => {
    return handle(req, res)
  })

  server.listen(3000)
})
```

## Prefetching

We will expose the route prefetching API as follows:

```js
import Link from 'next/prefetch'
```

By using that `<Link />` instead of `next/link`, a `ServiceWorker` will automatically prefetch the `href`.

We think this is the key differentiating feature of this framework, and decided to include it in the core. Every single usage of Next.js within our company uses prefetching and we have not yet found a case where it's not extremely beneficial to the end-user experience.

By making it explicit, the developer can also choose when not to prefetch:

```js
<Link href="/a" prefetch={false} />
<Link href="/b" />
```

or simply fall back to using `next/link`

## Other minor changes

- Webpack2 support
- Getting rid of the CDN to produce more efficient code-splitting bundles
- `getInitialProps` will receive an `ev` parameter with the event that originated the page load (in the case of for example, `popstate` or `click` on a `<Link />`)

# Next for Next

The main priorities right after `2.0.0` will be to land
- Custom runtimes support. We're particularly interested in running Next.js on top of Inferno and Preact. In the foreseeable future, however, Next.js will continue to work directly on top of React.
- Static site exporting via `next export`. This is potentially very interesting when combined with systems like Cordova / Phonegap

Some things we would like to contemplate for `3.0.0`, which we don't anticipate will be breaking or bloating changes:

- Making sure dynamic module loading is easy (either via `System.import` or `require.ensure`)
- Making sure you can "mount" next apps. For example, `/` could be your `homepage` next app, and `/blog` a sub-app