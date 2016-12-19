**Note: this page only applies to Next.js 2.0+**

## Introduction

Next.js allows you to use any 3rd-party JavaScript out of the box. In the case of CSS engines, however, it's useful to attach styles in the `<head>` of the page upon server-rendering.

To make `styled-components` be as effective as possible and avoid a ["flash of unstyled content"](https://en.wikipedia.org/wiki/Flash_of_unstyled_content), you can override `<Document>` to flush the styles.

## Adding the dependency

Start by adding `styled-components` to `package.json`. For this example, I used `1.2.1` and it should be compatible with the `1.x.x` API.

```json
{
  "dependencies": {
    "next": "latest",
    "styled-components": "1.2.1"
  }
}
```

## Defining a custom `<Document>`

Create `pages/document.js` with the following:

```jsx
import Document, { Head, Main, NextScript } from `next/document`
import styleSheet from 'styled-components/lib/models/StyleSheet'

export default class MyDocument extends Document {
  static async getInitialProps (ctx) {
    const renderPage = () => {
      styleSheet.flush()
      return ctx.renderPage()
    }
    const props = await Document.getInitialProps({ ...ctx, renderPage })
    const style = styleSheet.rules().map(rule => rule.cssText).join('\n')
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