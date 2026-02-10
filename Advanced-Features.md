Dalli includes several advanced features beyond basic get/set operations.

## Bulk Operations

### set_multi

Sets multiple keys in a single pipelined operation, significantly faster than individual `set` calls:

```ruby
dc = Dalli::Client.new('localhost:11211')
dc.set_multi({ 'key1' => 'val1', 'key2' => 'val2', 'key3' => 'val3' }, 3600)
```

Internally, `set_multi` uses [quiet mode](Quiet-Mode) to pipeline requests without waiting for individual responses.

### delete_multi

Deletes multiple keys in a single pipelined operation:

```ruby
dc.delete_multi(['key1', 'key2', 'key3'])
```

### get_multi

Fetches multiple keys efficiently using pipelined requests:

```ruby
results = dc.get_multi('key1', 'key2', 'key3')
# => { 'key1' => 'val1', 'key3' => 'val3' }  (missing keys omitted)
```

A block form is also available, which yields key/value pairs one at a time:

```ruby
dc.get_multi('key1', 'key2', 'key3') do |key, value|
  puts "#{key}: #{value}"
end
```

For very large batches (10,000+ keys), Dalli automatically interleaves sending requests with draining responses to prevent socket buffer deadlock.

## Metadata Retrieval

### get_with_metadata

Retrieves a value along with rich metadata from memcached. This leverages the meta protocol's ability to return flags and state in a single request:

```ruby
result = dc.get_with_metadata('my_key', return_cas: true, return_hit_status: true, return_last_access: true)
# => {
#   value: "cached_data",
#   cas: 12345,
#   hit_before: true,        # whether this key was previously accessed
#   last_access: 42,         # seconds since last access
#   won_recache: false,      # thundering herd: did we win recache rights?
#   stale: false,            # whether the item is stale
#   lost_recache: false      # whether another client is already recaching
# }
```

Options:

| Option | Description |
|--------|-------------|
| `:return_cas` | Include the CAS (compare-and-swap) value |
| `:return_hit_status` | Include whether the item was previously accessed |
| `:return_last_access` | Include seconds since last access |
| `:skip_lru_bump` | Don't update the item's position in the LRU |

## Thundering Herd Protection

### fetch_with_lock

Prevents multiple clients from simultaneously regenerating the same expensive cache entry. When a cached value expires, only one client "wins" the right to regenerate it, while other clients continue serving the stale value:

```ruby
result = dc.fetch_with_lock('expensive_query',
                            ttl: 3600,
                            lock_ttl: 30,
                            recache_threshold: 60) do
  # This block only executes for the client that wins recache rights
  ExpensiveModel.long_query
end
```

Parameters:

| Parameter | Description |
|-----------|-------------|
| `ttl:` | TTL for the newly cached value |
| `lock_ttl:` | How long the lock is held (seconds). If the winning client doesn't finish in time, another client can try |
| `recache_threshold:` | Start recaching this many seconds before the TTL expires. This allows proactive recaching before the value actually expires |

How it works:

1. Client requests the key with `vivify_ttl` and `recache_ttl` flags
2. If the value exists and isn't within the recache window, it's returned directly
3. If the value is within the recache window (or missing), memcached marks one client as the "winner"
4. The winning client executes the block, stores the new value, and returns it
5. Other clients get the stale value and don't execute the block

## Dynamic Namespaces

Namespaces can be set to a `Proc` for per-request or per-tenant scoping:

```ruby
dc = Dalli::Client.new('localhost:11211',
  namespace: -> { "tenant:#{Thread.current[:tenant_id]}" }
)

# In a request context:
Thread.current[:tenant_id] = 'acme'
dc.get('settings')  # actually fetches "tenant:acme:settings"

Thread.current[:tenant_id] = 'globex'
dc.get('settings')  # actually fetches "tenant:globex:settings"
```

The namespace separator (default `:`) can be customized:

```ruby
dc = Dalli::Client.new('localhost:11211',
  namespace: 'myapp',
  namespace_separator: '/'
)
dc.get('key')  # fetches "myapp/key"
```
