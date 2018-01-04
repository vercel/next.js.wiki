When debugging an application client side we usually rely into the Network in the development tools. With `on-demand-entries` it could be harder because the continuous requests to `/_next/on-demand-entries-ping`.

In Chrome this can be handled filtering that requests. To do that you can set the filter to `/^((?!on-demand-entries).)*$/`.

![](https://user-images.githubusercontent.com/321738/34555677-4dcd3af6-f133-11e7-8545-561aa67c903a.png)

After that you're not going to see any `on-demand-entries` request in that developer tool tab and you can see only the requests you care about.