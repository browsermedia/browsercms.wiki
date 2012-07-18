## Improve how Portlets API

There are a number of features that could be added to portlets to reduce the amount of custom code required to do interesting things. Here's a few

### Accessing the current page

required current behavior
```
def render
  @page = @controller.instance_variable_get("@page")
end
```

### Enhancing existing modules or blocks

1. Create a project specific subdirectory i.e. `lib/project_name`
2. Create a module with a matching name:

```
# In lib/project_name/page_comment_extensions.rb
module ProjectName
  module PageCommentExtensions
    extend ActiveSupport::Concern

    included do
      scope :published, where(:published => true)
    end

    def some_method
      # Do whatever
    end

    module ClassMethods
      def columns_for_index
        [{:label => "Path", :method => :path},
         {:label => "Name", :method => :name}]         
      end
    end
  end
end
```

3. Include the module so it will work in both development and production

```
# In config/application.rb
config.to_prepare do
  BcmsPageComments::PageComment.send(:include, ProjectName::PageCommentsExtensions)
end
```