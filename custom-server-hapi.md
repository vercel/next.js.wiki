production env

```bash
node:8.9.2
hapi:17.2.0
next:4.2.1
```

```js
// server.js
const Hapi = require('hapi');
// const plugins = require('./plugins');
//  初始化服务对象
const server = Hapi.server({
  host:process.env.HOST||'127.0.0.1',
  port:process.env.PORT||3003,
  load:{
    sampleInterval:100
  },
  state:{
    ignoreErrors:true
  }
});

// 封装内部组件，暴露出去
const internals = {};
internals.server = server;
internals.startup = async function(){
  try {
    // 注册组件
    // await this.server.register(plugins);
    // 启动服务
    await this.server.start();
    console.log('服务启动成功:',this.server.info)
  } catch (e) {
    console.error('服务启动异常:',e);
  }
}

module.exports =internals;

```
```js
// route.js
// react 服务器端渲染 路由
module.exports = function(app){
  const {server} = require('../server');
  const defaultHandlerWrapper = (app)=>{
    const handler = app.getRequestHandler();
    return async ({raw,url},h)=>{
      let result = await handler(raw.req,raw.res,url);
      h.close();
    }
  }
  server.route({
    method:'GET',
    path:'/{p*}',
    handler:defaultHandlerWrapper(app)
  })
};
```
```js
// index.js startUp server

const next = require('next');
const dev = process.env.NODE_ENV === 'development';
const app = next({ dev });
const server = require('./server');

app.prepare()
.then(()=>{
  console.log('next 服务成功');
  // 路由注入
  require('./routes/react.route')(app);
  // 启动服务
  server.startup();
})
.catch(err=>{
  console.error('next 服务 异常');
  console.error(err);
})
```

