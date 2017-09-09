When debugging an application client side we usually rely into the Network in the development tools. With `on-demand-entries` it could be harder because the continuous requests to `/_next/on-demand-entries-ping`.

In Chrome this can be handled filtering that requests. To do that you can add the filter `^((?!on-demand-entries).)*$` with and check the Regex option.

![](https://user-images.githubusercontent.com/6847633/29685136-5e6505ba-88c9-11e7-8590-d5f654d3b051.png)

After that you're not going to see any `on-demand-entries` request in that developer tool tab and you can see only the requests you care about.