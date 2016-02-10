Relationships describe the connections between various resources. By design, JSONAPI only allows the nesting of relationships at one deep within the URL path. These are available at two distinct paths:

* The related object(s) path: `/:resource/:relationship_name` which returns the actual related resources.
* The relationship path: `/:resource/relationships/:relationship_name` which returns identifiers to the various relationship resources. 

The relationship path is used for modifying the relationships of the resources themselves, where as the related objects path is primarily a way to read the related objects, and SOMETIMES to create objects where the data itself has a requirement to be associated upon creation.

There are two relationship methods available for resources. `#relates_to_one` and `#relates_to_many`.

#### `#relates_to_one`

Relates to one defines singular relationships, these relationships support a `create`, `show`, and `replace` method within their block definition. Optionally, if the name of the relationship does not match a resource, a `resource` option may be provided.

example:

```
MyApi.define_resource :users do
  relates_to_one :profile, resource: :profile do
    create do |context|
      # ... create logic
    end

    replace do |context|
      context.owner.update_attributes(profile: context.related_resource)
    end

    delete do |context|
      context.owner.update_attributes(profile: nil)
    end
  end
end
```