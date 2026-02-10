To get started with Dalli, you will need to:

1. Ensure you have **Ruby 3.2+** installed
2. Ensure you have **memcached 1.6+** installed and running
3. Run `gem install dalli` to install Dalli from Rubygems

Once you've completed these steps, you should be able to run the following Ruby script:

```ruby
require 'dalli'

options = { namespace: "app_v1", serializer: JSON }
dc = Dalli::Client.new('localhost:11211', options)

dc.set('abc', 123)
from_cache = dc.get('abc')
# => 123
```

If everything is set up correctly, you should find that `from_cache` has the value `123`.

## Bulk Operations

Dalli supports efficient bulk operations using pipelined requests:

```ruby
# Set multiple keys at once
dc.set_multi({ 'key1' => 'val1', 'key2' => 'val2', 'key3' => 'val3' }, 3600)

# Fetch multiple keys at once
results = dc.get_multi('key1', 'key2', 'key3')
# => { 'key1' => 'val1', 'key2' => 'val2', 'key3' => 'val3' }

# Delete multiple keys at once
dc.delete_multi(['key1', 'key2', 'key3'])
```

## Next Steps

* [Client Options](Dalli::Client-Options) — configure serialization, compression, timeouts, and more
* [Server Configuration](Server-Configuration) — multi-server setups, weights, and UNIX sockets
* [Advanced Features](Advanced-Features) — metadata retrieval, thundering herd protection, and dynamic namespaces
* [Using Dalli with Rails](Using-Dalli-with-Rails) — cache store and session store integration
