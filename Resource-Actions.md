Each action has predefined set of available actions that adhere to the JSONAPI spec. They are `#create`, `#list`, `#read`, `#update`, and `#delete`. Addition actions apply to [[Resource Relationships]], which we will cover in that section. Each action must be defined in a `#define_resource` block, covered in [[Define a Resource]].

#### `#create`
Create allows the creation of assets via the `POST` method on the resource root. This action is not defined by default and requires you to define it to expose its request.

```ruby
create do |context|
  context.scope.create context.request_attributes
end
```

#### `#list`
List allows for the listing of assets via the `GET` method on the resource root, no block is required here, as it will simply try and return the `#collection` as defined in [[Resource Helpers]].

```ruby
list
```

or with a block:

```ruby
list do |context|
  # ...list logic
end
```

#### `#read`
Read is the method for reading a resource via the `GET` method on the resource with a provided `id`. This action is defined for you by default and will use the `#instance` as defined in [[Resource Helpers]].

```ruby
read
```

or with a block:

```ruby
read do |context
  # ... read logic
end
```

#### `#update`
Update is the method for updating a resource via the `PATCH` method on the resource with a provided `id`. This action is not defined by default and requires you to define it to expose its request.

```ruby
update do |context|
  context.instance.update_attributes context.request_attributes
end
```

#### `#delete`

Update is the method for updating a resource via the `DELETE` method on the resource with a provided `id`. This action is not defined by default and requires you to define it to expose its request.

```ruby
delete do |context|
  context.instance.destroy
end
```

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

Also see: [[Caching]], [[Built in Contexts]]


