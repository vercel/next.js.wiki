# I'm using a library which throws 'window is undefined'

Next.js is a universal library, which means it executes code first server-side, then client-side. The `window` object is only present client-side, so if you absolutely need to have access to it in some React component, you should put that code in `componentDidMount`. This lifecycle method will only be executed on the client.