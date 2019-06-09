```jsx
import React from 'react'
import Router from 'next/router'

export default class extends React.Component {
  static async getInitialProps({ res }) {
    if (res) {
      res.writeHead(302, {
        Location: '/about'
      })
      res.end()
    } else {
      Router.push('/about')
    }
    return {}
  }
}
```