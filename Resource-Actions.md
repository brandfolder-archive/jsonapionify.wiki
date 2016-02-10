Each action has predefined set of available actions that adhere to the JSONAPI spec. They are `#create`, `#list`, `#read`, `#update`, and `#delete`. Addition actions apply to [[Resource Relationships]], which we will cover in that section. Each action must be defined in a `#define_resource` block, covered in [[Define a Resource]].

#### `#create`

#### `#list`

#### `#read`

#### `#update`

#### `#delete`

## Custom Requests
By default all requests are handled by accepting the jsonapi content-type `application/vnd.api+json`. In order to support other media-type requests, you may pass in a custom `content_type` option. 

For example if I wanted to handle the upload of a binary stream:

```ruby
create content_type: 'application/octet-stream' do |context|
  file = File.new(SecureRandom.hex){ |f| f.write context.request.body.read }
  context.instance.path = file.path
end
```

## Custom Responses
By default, all requests accept a response of the jsonapi content-type `application/vnd.api+json`. In order to support other responses, an action may be chained with a `response` method.

For example if I wanted to return javascript:

```ruby
create do |context|
  # ... create logic
end.response(accept: 'application/javascript') do |context|
  "alert('instance id: #{context.instance.id} was created')"
end
```


