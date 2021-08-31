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

### GRPC::RpcServer configuration

To customize parameters for the underlying GRPC::RpcServer, such as the size of the gRPC thread pool,
you can pass them in via Gruf.rpc\_server\_options.

```ruby
Gruf.configure do |c|
  # The size of the underlying thread pool. No more concurrent requests can be made
  # than the size of the thread pool.
  c.rpc_server_options = c.rpc_server_options.merge(pool_size: 100)
end
```

[Gruf uses](https://github.com/bigcommerce/gruf/blob/bb3800e2487398cdf7acbdaef30e3927869f611f/lib/gruf/configuration.rb#L49) the [`DEFAULT_POOL_SIZE` from `grpc`](https://github.com/grpc/grpc/blob/master/src/ruby/lib/grpc/generic/rpc_server.rb#L163) to determine the default thread pool size - `30`. Therefore, each Gruf process can handle 30 concurrent requests.

You should tune this number to match your application performance characteristics to ensure your application is not being starved of CPU or RAM. 

Additionally, you will need to ensure that your ActiveRecord database connection pool size matches or exceeds the gRPC pool size if each thread needs to be able to make database calls concurrently. Your database (MySQL or Prostgres) max user connections setting should be adjusted to ensure each database connection in the ActiveRecord connection pool can establish a valid connection.

### Upgrading

Make sure to review [UPGRADING.md](https://github.com/bigcommerce/gruf/blob/master/UPGRADING.md)
if you are upgrading gruf between minor or major versions.

----

Next: [Generating Stubs](https://github.com/bigcommerce/gruf/wiki/Server:-Generating-Stubs)
