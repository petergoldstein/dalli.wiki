In addition to the [Server Configuration](Server-Configuration), the `Dalli::Client` can take a number of options that impact its behavior.

### General Options

* **namespace** (string or Proc, default nil) - if specified, prepend each key with this value to provide simple namespacing. Can be a Proc for dynamic per-request namespaces (e.g., `-> { "tenant:#{Thread.current[:tenant_id]}" }`).
* **namespace_separator** (string, default `":"`) - the character used to separate the namespace from the key. Must be a single non-alphanumeric character.
* **expires_in** (int, default 0) - default TTL for memcached entries in seconds. Can be overridden on a per-request basis. Default value of 0 corresponds to no expiration.
* **cache_nils** (bool, default false) - if true Dalli will not treat cached `nil` values as 'not found' for `#fetch` operations.
* **value_max_bytes** (int, default 1024 * 1024) - maximum allowed size in bytes for a memcached entry. The default for memcached is 1 MB, but this can be adjusted with the `-I` parameter. If adjusted in memcached, the corresponding value should be specified here.
* **threadsafe** (bool, default true) - if true the `Dalli::Client` can be safely shared between threads. When using a connection pool, set this to false.
* **digest_class** (class implementing hexdigest, default `Digest::MD5`) - used to truncate keys that would otherwise exceed the maximum allowed key length for memcached (250 bytes) while maintaining uniqueness.

### Serialization and Compression Options

* **serializer** (class implementing dump/load, default `Marshal`) - class used to serialize Ruby values. Can be set to `JSON` or any class responding to `dump` and `load`. See [Understanding Serialization and Compression](Understanding-Serialization-and-Compression) for details.
* **raw** (bool, default false) - when set at the client level, disables serialization and compression entirely. Only String values are supported. This is useful when the caller handles its own serialization (e.g., Rails' `ActiveSupport::Cache`). Note: this is different from the per-request `:raw` option which converts values to strings but still uses the serialization pipeline.
* **compress** (bool, default true) - if true, compress values that exceed the `compression_min_size`.
* **compression_min_size** (int, default 4096) - values whose serialized byte size exceeds this threshold will be compressed.
* **compressor** (class implementing compress/decompress, default `Dalli::Compressor`) - the class used for compression. The default uses Zlib DEFLATE. `Dalli::GzipCompressor` is also available for gzip compression.
* **string_fastpath** (bool, default false) - when true, simple String values skip the serializer and are stored directly with encoding information in the bitflags. This avoids Marshal overhead for plain strings.
* **silence_marshal_warning** (bool, default false) - suppresses the security warning logged when using the default Marshal serializer. Only use this if you understand the security implications and have other mitigations in place.

### Failover / Retry Options

* **failover** (bool, default true) - if true, Dalli will attempt to failover requests to a different server if the primary server is unreachable.
* **socket_max_failures** (int, default 2) - the maximum number of consecutive network failures before a server is marked as down.
* **socket_failure_delay** (float, default 0.1) - seconds the current thread will sleep before attempting a reconnect.
* **down_retry_delay** (int, default 30) - once a server is marked as down, the minimum number of seconds before checking if it's reachable again.

### Socket Options

* **keepalive** (bool, default true) - if true, TCP keepalive is enabled for the memcached sockets.
* **sndbuf** (int, default nil) - if set, configures the SO_SNDBUF for the TCP socket to this value in bytes.
* **rcvbuf** (int, default nil) - if set, configures the SO_RCVBUF for the TCP socket to this value in bytes.
* **ssl_context** (instance of `OpenSSL::SSL::SSLContext`, default nil) - if set, Dalli will create SSL/TLS connections to the memcached servers. See [Using Dalli with SSL/TLS](Using-Dalli-with-SSL-TLS).
* **socket_timeout** (int, default 1) - timeout in seconds for socket operations. For pipelined operations like `get_multi`, this is the timeout for the entire operation.

### OpenTelemetry Options

* **otel_db_statement** (`:include`, `:obfuscate`, or `nil`, default nil) - controls the `db.query.text` span attribute. `:include` logs the full operation and key(s), `:obfuscate` replaces keys with `?`, and `nil` omits the attribute. See [OpenTelemetry Tracing](OpenTelemetry-Tracing).
* **otel_peer_service** (string, default nil) - when set, adds a `peer.service` span attribute for logical service naming in distributed traces.
