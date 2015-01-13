You can create an actual `Datasource::Base` subclass instead of using `datasource_module`. This makes sense if your model is already big or you have a lot of loaders. If you don't create the subclass yourself, it will actually be generated when datasource is first used, so there is no difference in performance or complexity.

The datasource subclass will be found by name:
```ruby
class UserDatasource < Datasource::From(User)
  loader :my # ...
end
```
```ruby
class User < ActiveRecord::Base
end
```
Or you can specify it explicitly:

```ruby
class User < ActiveRecord::Base
  def default_datasource
    UserDatasource
  end
end
```