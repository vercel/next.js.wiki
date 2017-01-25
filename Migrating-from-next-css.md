Starting from version `2.0.0` the idiomatic way of styling components in next is using [styled-jsx](https://github.com/zeit/styled-jsx) that allows scoped full css support with a tiny runtime fingerprint. To learn how to use `styled-jsx` you can [read the docs](https://github.com/zeit/styled-jsx) or look at some of the next [examples](https://github.com/zeit/next.js/tree/master/examples) starting with the [basic css](https://github.com/zeit/next.js/tree/master/examples/basic-css) one.

You can either move your code to use `styled-jsx` or keep using your favorite css library for your project. Most styling libraries will work well with next in the client but need some extra code to work properly in the server. We provide examples for integrating the most popular libraries:

- [Glamor](https://github.com/zeit/next.js/tree/master/examples/with-glamor)
- [Aphrodite](https://github.com/zeit/next.js/tree/master/examples/with-aphrodite)
- [CXS](https://github.com/zeit/next.js/tree/master/examples/with-cxs)
- [Styled components](https://github.com/zeit/next.js/tree/master/examples/with-styled-components)
- [Styletron](https://github.com/zeit/next.js/tree/master/examples/with-styletron)
- [Fela](https://github.com/zeit/next.js/tree/master/examples/with-fela)

### A styled-jsx example

`styled-jsx` attempts to stay as close as possible to normal CSS, but in a completely isolated way. Selectors only impact the JSX definitions of your component.

Before, with `glamor` you would do:

```js
const MyComponent = () => (
  <div className={styles}>
    <p>Hello World</p>
  </div>
)

const styles = style({
  font: '15px Helvetica, Arial, sans-serif',
  background: '#eee',
  padding: '100px',
  textAlign: 'center',
  transition: '100ms ease-in background',
  ':hover': {
    background: '#ccc'
  }
})
```

With `styled-jsx`, which is built-in in Next 2.0+ the equivalent CSS is:

```jsx
const MyComponent = () => (
  <div className='hello'>
    <p>Hello World</p>
    <style jsx>{`
      .hello {
        font: 15px Helvetica, Arial, sans-serif;
        background: #eee;
        padding: 100px;
        text-align: center;
        transition: 100ms ease-in background;
      }
      .hello:hover {
        background: #ccc;
      }
    `}</style>
  </div>
)
```