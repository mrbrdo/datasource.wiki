You can create an actual `Datasource::Base` subclass instead of using `datasource_module`. This makes sense if your model is already big or you have a lot of loaders. If you don't create the subclass yourself, it will actually be generated when datasource is first used, so there is no difference in performance or complexity.

Example:
```ruby
class UserDatasource < Datasource::From(User)
  loader :my # ...
end
```
```ruby
class User < ActiveRecord::Base
  @default_datasource = UserDatasource
end
```