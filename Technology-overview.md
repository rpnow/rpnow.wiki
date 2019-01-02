## Server technology
The RPNow server is a simple HTTP server which serves a web client and several REST API endpoints. It uses the [Express](https://expressjs.com/) framework and several supporting packages to accomplish this.

To store RP data, RPNow uses [SQLite](https://www.sqlite.org/), but only through a custom abstraction layer which is treated more like an append-only document store. This will hopefully allow future updates to add to the "schema" without having to actually worry about database migrations. It also allows for quickly checking for updates, as well as tracking document revisions. More specific information about this database format will be documented later.


## Web client technology
The technology chosen for the web client intends to meet the following conditions:

1. Reasonably approachable code, even for novice web developers
2. Avoids huge, monolithic JavaScript files while developing
3. Doesn't require the browser to download dozens of tiny JavaScript files in the real world
4. Doesn't require being rebuilt after being changed

To satisfy these requirements, the client uses plain HTML, CSS, and JavaScript. It encapsulates these inside of [the Vue.js framework](https://vuejs.org/) and its [single-file components.](https://vuejs.org/v2/guide/single-file-components.html) These components are automatically combined and served from the server using the [express-vue library](https://github.com/express-vue/express-vue), which will hopefully be transparent to the frontend developer.

To make AJAX requests to the server, we use [Axios](https://github.com/axios/axios).

No CSS frameworks or component libraries are used for the site; all styles are custom, plain CSS.
