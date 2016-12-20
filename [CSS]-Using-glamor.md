**Note: this page only applies to Next.js 2.0+**

## Introduction

Next.js allows you to use any 3rd-party JavaScript out of the box. In the case of CSS engines, however, it's useful to attach styles in the `<head>` of the page upon server-rendering.

To make `glamor` be as effective as possible and avoid a ["flash of unstyled content"](https://en.wikipedia.org/wiki/Flash_of_unstyled_content), you can override `<Document>` to flush the styles.

## Adding the dependency

Start by adding `glamor` to `package.json`. For this example, I used `2.20.12` and it should be compatible with the `2.x.x` API.

```json
{
  "dependencies": {
    "next": "latest",
    "glamor": "2.20.12"
  }
}
```

Make sure it's installed by running `npm install` or `yarn`.

## Defining a custom `<Document>`

Create `pages/_document.js` with the following:

```jsx
import Document, { Head, Main, NextScript } from `next/document`
import { renderStatic } from 'glamor/server'

export default class MyDocument extends Document {
  static async getInitialProps (ctx) {
    let style
    const renderPage = () => {
      const { html, css } = renderStatic(ctx.renderPage)
      style = css
      return html
    }
    const props = await Document.getInitialProps({ ...ctx, renderPage })
    return { ...props, style }
  }

  render () {
    return (
     <html>
       <Head>
         <style dangerouslySetInnerHTML={{ __html: this.props.style }} />
       </Head>
       <body>
         <Main />
         <NextScript />
       </body>
     </html>
    )
  }
}
```