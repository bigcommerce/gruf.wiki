
From there, you can instantiate a client given a stub service (say on an Jobs service with a GetJob call):

```ruby
require 'gruf'

id = args[:id].to_i.presence || 1

begin
  # Note that you'll need to require the service stubs first before doing this. Also note 
  # that the service you specify in the client does _not_ include the "::Service" postfix.
  client = ::Gruf::Client.new(service: ::Demo::Jobs)
  response = client.call(:GetJob, id: id)
  puts response.message.inspect # This will output the ::Demo::GetJobResp object
rescue Gruf::Client::Error => e
  puts e.error.inspect # If an error occurs, this will be the underlying error object
end
```

Note this returns a response object. The response object can provide `trailing_metadata` as well as a `execution_time`.

----

Next: [Client: Interceptors](https://github.com/bigcommerce/gruf/wiki/Client:-Interceptors)