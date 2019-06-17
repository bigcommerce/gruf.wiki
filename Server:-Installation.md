Installing gruf as a server is fairly straightforward. First, add the gem to your Gemfile:

```ruby
gem 'gruf'
```

Then in an initializer or before use:

```ruby
require 'gruf'
```

You can configure and customize Gruf further:

```ruby
Gruf.configure do |c|
  c.server_binding_url = 'grpc.service.com:9003'
end
```

Make sure to review [UPGRADING.md](https://github.com/bigcommerce/gruf/blob/master/UPGRADING.md)
if you are upgrading gruf between minor or major versions.

----

Next: [Generating Stubs](https://github.com/bigcommerce/gruf/wiki/Server:-Generating-Stubs)
