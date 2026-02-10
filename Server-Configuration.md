Users of the Dalli client need to specify a configuration of servers as the first argument when initializing a `Dalli::Client` object. This argument defines the set of memcached servers that the client will connect to, along with optional weighting parameters.

This argument can take one of three forms:

* an array of strings
* `nil`
* a string

In the last case, where a string is passed, it is simply wrapped in an Array and processing continues as if an array containing the single string was passed to the Dalli client.

## Nil - Default Value

Note that while the servers configuration argument is required, it can take a `nil` value - indicating the default should be used.

When the argument is `nil`, Dalli first checks the value of the `MEMCACHE_SERVERS` environment variable. If the environment variable is set, then the client behaves as if that string value was passed as the configuration argument.

If the `MEMCACHE_SERVERS` environment variable is not set, then the client behaves as if the initial configuration argument was the string array `['127.0.0.1:11211']`

## Parsing the String Array

To generate the final configuration Dalli iterates through each entry in the argument array. Each array entry is parsed as a `CSV` string, split into multiple entries in the output array as appropriate. Any empty values are eliminated from the output array.

As a concrete example, consider the two entry argument

`['abc.example.com', 'def.example.net:12345:4,198.51.100.31:11211,[2001:db8:ffff:ffff:ffff:ffff:ffff:ffff]:11222,']`

This would be parsed into the four entry output

`['abc.example.com', 'def.example.net:12345:4', '198.51.100.31:11211', '[2001:db8:ffff:ffff:ffff:ffff:ffff:ffff]:11222']`

Each of the entries in the output are then processed as individual server configurations.

## Individual Server Configuration Strings

Configuration for an individual server can take one of two forms:

* A colon separated string of (host or IP, port, weight) where both port and weight are optional. IPv6 values must be enclosed in square brackets.
    * Examples:
        * `'localhost'`
        * `'127.0.0.1:12345'`
        * `'abc.example.org:22222:3'`
        * `'[2001:db8:ffff:ffff:ffff:ffff:ffff:ffff]:11222'`
* A colon separated string of (UNIX socket, weight) where the weight is optional. This form is not supported on Windows.
    * Examples:
        * `'/var/run/memcached/socket'`
        * `'/tmp/xyz:3'`
* A URI with a `memcached` scheme. This form is primarily useful for compatibility with hosted memcached services that provide connection strings as URIs.
    * Examples:
        * `'memcached://127.0.0.1'`
        * `'memcached://cache.example.com:12345'`
    * Note: Dalli 5.0 removed SASL authentication. Any username/password embedded in the URI will be ignored with a warning.
