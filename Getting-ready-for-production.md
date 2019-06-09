# Getting ready for production

## Using express
Use an custom express server like [custom-server-express](https://github.com/zeit/next.js/tree/master/examples/custom-server-express)

### Adding gzip [compression](https://github.com/expressjs/compression) to express
Add this to the server.js
```javascript
const compression = require('compression')  
...
app.prepare()  
.then(() => {  
  const server = express()  
  server.use(compression()) 
... 
```

### Adding LRU cache to express

- https://github.com/Sly777/ran/blob/master/server.js
- https://www.scaleapi.com/blog/increasing-the-performance-of-dynamic-next-js-websites
