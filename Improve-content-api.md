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

### Migrating data

Updating the views that are stored in the database is a bit of duplication. First, you need to update the code view (i.e. app/views/cms/model_name/render.html.erb. Then you need to write some code to update the view, like so:

```
# In db/migrate/XYZ_my_update.rb
  def change
    update_portlet_template('My Custom Portlet') do |template|
      template.gsub("<% form_tag", "<%= form_tag") # Rails 3 syntax change
    end
  end

  def update_portlet_template(name)
    portlet = Cms::Portlet.where(:name => name).first
    if portlet
      portlet.template = yield(portlet.template)
      portlet.save!
      puts "Updated #{portlet} template"
    else
      puts "Couldn't find a portlet named #{name}' to update its template. You will need to manually update it."
    end
  end
```