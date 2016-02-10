
### Defining a Resource
Resources are the meat of your application, without resources you don't have a very functional API. To define a resource use `MyApi.define_resource :name` with a provided block. You will want to put your resources in directory of the underscored name of the API itself, and in the same directory as the api definition. i.e. a resource names `users` for `MyApi`, defined at `/app/apis/my_api.rb` would be placed at `/app/apis/my_api/users.rb`. Again, as with APIs there are some helpers to help you document you resources. In addition to the documentation you provide manually, each resource with automatically document its available requests.

```ruby
PublicApi.define_resource :users do

  # Give your resource a description
  description <<-markdown
    This is the users resource, anything you write here will be seen as markdown and
    be visible at the top of this resource section within the documentation.

    ## Header
    Using headers here will automatically populate the table of contents.
  markdown

end
```

To get started with your resource, refer to [[Resource Helpers]] and [[Resource Actions]]