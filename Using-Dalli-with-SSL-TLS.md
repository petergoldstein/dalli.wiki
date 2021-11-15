Dalli supports SSL/TLS connections to memcached servers.

Configuring a SSL/TLS connection requires:

* A PEM file containing the certificate chain for the certificate authority (CA) that signed the memcached servers' certificates.
* Specification of the SSL version to be used for the connection.

An example of how to configure a Dalli client using SSL/TLS given the above is below:

```ruby
require 'dalli'
require 'openssl'

server_configuration = 'localhost:11212'

ssl_context = OpenSSL::SSL::SSLContext.new
ssl_context.ca_file = <path to PEM file>
ssl_context.ssl_version = <OpenSSL SSL version constant> # e.g. :TLSv1_2
ssl_context.verify_hostname = true # Skip this line if using JRuby
ssl_context.verify_mode = OpenSSL::SSL::VERIFY_PEER

dc = Dalli::Client.new(server_configuration, ssl_context: ssl_context)
dc.set('abc', 123)
from_cache = dc.get('abc')
```
