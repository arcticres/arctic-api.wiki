If you intend to use the Arctic API to provide live information on your website, or in any other high usage area, it is strongly recommended to use the caching functionality that is built into this implementation. Caching will allow OAuth tokens and object data to be fetched from the cache rather than via a query whenever possible, speeding up many common operations. By default, the API will use common caching mechanisms if they are available on the server, although you can override the cache type, provide configuration details and customize what is cached and for how long.

By default, the code looks for the presence of any of the following extensions and uses them for caching (in order):

* [APC](http://php.net/manual/en/book.apc.php) - Likely to be deprecated, due to a lack ongoing development.
* [XCache](https://xcache.lighttpd.net)

If none of the above extensions can be found, the system will performs "local" caching which will cache information within the current session so repeated load calls to the same object will only require a single request.

In addition, the system can be configured to use the following extensions for caching:

* [Memcache](http://php.net/manual/en/book.memcache.php)

To configure a custom cache, simply include a `cache` value in the parameters used to initialize the API.