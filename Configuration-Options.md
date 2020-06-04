# Available configuration options

* `host (String)`: host to serve on
* `port (Number)`: port to serve on
* `keyLength (Number)`: length of keys to generate
* `maxDocumentLength (Number)`: max age of documents
* `staticMaxAge (Number)`: max age of static assets
* `useBrotli (Boolean)`: to use brotli or to not use brotli
* `useGzip (Boolean)`: to use gzip or to not use gzip (that is the question)
* [`dbOptions`](#database-options)
* [`rateLimits`](#rate-limiting)
  * `requests (Number)`
  * `every (Number)`

### Rate Limiting

Spacebin has builtin rate-limiting thanks to [`koa-ratelimit`](https://github.com/koajs/ratelimit). We use a [`Map()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) to store data related to rate limiting.

There are two options related to configuring `koa-ratelimit`:

* `requests (Number)`
* `every (Number)`

`requests` is the amount of requests that can be made by an IP in the time specified by `every` before rate-limiting starts occurring. The value of `every` is in milliseconds.

### Database Options

...

# Future configuration options

These options **may or may not** be available to users in a future release.

Currently there are no planned future configuration options.

# Deprecated configuration options

These options are no longer available to users. They may have been renamed or outright removed.

Currently every configuration option that has been in spacebin is still in spacebin.