Configuration
---------------------

Dalli drops right into Rails and can replace the default :mem_cache_store.  All of Rails' cache configuration is in `config/environments/RAILS_ENV.rb`.  These are the relevant variables:

    # Global enable/disable all memcached usage
    config.perform_caching = true
    # Disable/enable fragment and page caching in ActionController
    config.action_controller.perform_caching = true
    # The underlying cache store to use.
    config.cache_store = :dalli_store, 'localhost:11211'
    # The session store is completely different from the normal data cache
    config.session_store = :dalli_store, 'localhost:11211'

API
----------

The Rails caching API is directly accessible via `Rails.cache`.  You don't need to use the Dalli API directly:

    Rails.cache.fetch('some-data', :expires_in => 1.hour) do
        SomeBigModel.long_query
    end

Please read [Caching with Rails](http://guides.rubyonrails.org/caching_with_rails.html) for in-depth guide to caching with Rails.