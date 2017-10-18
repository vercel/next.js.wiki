# Getting ready for production

## Adding gzip [compression](https://github.com/expressjs/compression) to express
1. Use an custom express server like [custom-server-express](https://github.com/zeit/next.js/tree/master/examples/custom-server-express)

2. Add this to the server.js
```javascript
const compression = require('compression')  
.  
.  
app.prepare()  
.then(() => {  
  const server = express()  
  server.use(compression())  
```

 
