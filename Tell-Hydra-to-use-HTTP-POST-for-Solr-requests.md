Requires: Blacklight 4.6.3 or higher

Add the following to a Rails initializer (or similar mechanism):

```ruby
Blacklight::Configuration.default_values[:http_method] = :post
```