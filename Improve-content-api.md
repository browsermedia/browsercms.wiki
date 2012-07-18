## Improve how portlets work

There are a number of features that could be added to portlets to reduce the amount of custom code required to do interesting things. Here's a few

### Get the current page

Current behavior
```
def render
  @page = @controller.instance_variable_get("@page")
end
```