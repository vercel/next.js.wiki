```jsx
import React from 'react'
export default class extends React.component {
  static async getInitialProps({ res }) {
    if (res) {
      res.writeHead(301, {
          Location: 'http://example.com'
      })
      res.end()
      res.finished = true
    } else {
      Router.replace('http://example.com')
    }
    return {}
  }
}
```