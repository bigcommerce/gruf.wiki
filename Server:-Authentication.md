
### Basic Authentication

Gruf comes packaged in with a Basic Authentication interceptor. It takes in an array of supported
username and password pairs (or password-only credentials).

In Server:

```ruby
Gruf.configure do |c|
  c.interceptors.use(
    Gruf::Interceptors::Authentication::Basic,
    credentials: [{
      username: 'my-username-here',
      password: 'my-password-here',
    },{
      username: 'another-username',
      password: 'another-password',
    },{
      password: 'a-password-only'
    }]
  )
end
```

In Client:

```ruby
require 'gruf'

id = args[:id].to_i.presence || 1

options = {
  username: ENV.fetch('DEMO_THING_SERVICE_USERNAME'),
  password: ENV.fetch('DEMO_THING_SERVICE_PASSWORD')
}

begin
  client = ::Gruf::Client.new(service: ::Demo::ThingService, options: options)
  response = client.call(:GetMyThing, id: id)
  puts response.message.inspect
rescue Gruf::Client::Error => e
  puts e.error.inspect
end
```

Supporting an array of credentials allow for unique credentials per service, or for easy credential
rotation with zero downtime.

### Using Other Forms of Authentication

The authentication setup for gruf is just an interceptor, so implementing an alternative authentication method is as simple as creating a new interceptor for it.

---

Next: [Server: Interceptors](https://github.com/bigcommerce/gruf/wiki/Server%3A-Interceptors)