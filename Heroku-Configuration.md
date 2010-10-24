To get Dalli to use the Heroku memcache server, make sure you have the following:

    # config/environments/production.rb
    config.cache_store = :dalli_store, ENV['MEMCACHE_SERVERS']

    # Gemfile
    gem 'dalli'
    gem 'memcached-northscale', :require => 'memcached'

 