**This has been ***removed*** in Next.js 5.1**

This error usually occurred when a user tries to navigate some pages which there's a new deployment is happening. Here's how this error could happen.

1. We've deployed v1 and the user has loaded an app with v1.
2. Now we've deployed v2 and v1 is no longer available.
3. User is navigating to a new page in the client side.
4. Now app is asking for the the related page with the version "v1" from the server.
5. Since our server is in "v2", it doesn't know about "v1"
6. Then it'll throw an error

## How To Handle This Error

Usually you can get rid of this error with a reload. So, we provide a hook where you can do that. 

```js
import Router from 'next/router'

Router.onAppUpdated = function(nextRoute) {
  location.href = nextRoute
}
```

> Make sure to do this is in a module which is imported by every page in your app.