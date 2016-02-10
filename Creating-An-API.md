### Creating Your API

Api's are created by inherited from the `JSONAPIonify::Api::Base` class. Although most of the API is self documenting, there are helper methods to help you be a little more verbose. *Refer to the comments inline*:

```ruby
class PublicApi < JSONAPIonify::Base

  # Set the title of the API, this is the class name by default.
  title "My PublicApi"

  # Give your api a more verbose description.
  description <<-markdown
    Welcome to our public api, anything you write here will be seen as markdown and
    be visible at the top of your documentation page.

    ## Header
    Using headers here will automatically populate the table of contents.
  markdown

  # Add some links to your documentation so that your users can easily access
  # other resources.
  link 'Create an Account', 'http://mysite.com/signup'

  # Set the order of resources in your documentation, the default is alphabetical
  # order, don't worry, anything you don't specify here will be appended in
  # alphabetical order on the bottom.
  documentation_order(%i{
    posts
    comments
    users
  })

end
```

Now that you have created your API, [[Define a Resource]]