To get Dalli to use the Heroku memcache server, make sure you are using 0.10.1 or later.  You need do nothing special in your configuration - Dalli will pick up the MEMCACHE_SERVERS environment variable and use those server(s).

    # config/environments/production.rb
    config.cache_store = :dalli_store

    # Gemfile
    gem 'dalli'