BrowserCMS 3.4.x will be compatible with Rails 3.1.x. In order to use existing modules with this version of browsercms, they also need to be upgraded to work against browsercms 3.4.x (and rails 3.1). To help simplify this process, we have updatedthe command line tool in the BrowserCMS gem, called @bcms-upgrade@. This tool can be run on an existing BrowserCMS 3.3.x module to upgrade it.

h2. What Changed in 3.4.x?

Here's the changes for 3.4.x that will affect modules.

* Asset Pipeline - Modules can now include their JS/HTML/CSS/Images via the Asset pipeline, which allows for improved code organization.
* Namespaced Classes - Nearly all the Core CMS classes are now namespaced under Cms::, which should allow BrowserCMS (and modules) to be added to other projects without namespacing conflicts. 

h2. How to Upgrade

First things first: *Check in* your module code. Upgrading a module is going to delete and alter a large number of files. This upgrade script assumes that the project is managed in Git, and will use Git to revert some files during the script.

Here's what you need to do inside your project's directory

```
$ gem install browsercms
$ bcms-upgrade upgrade
```

This will modify a whole bunch of files. From there, you will need to make some further tweaks, depending on how your module  works.

h3. Manual Edits

The examples below assume a module called 'bcms_petstore' wherever paths are used.

h4. Configuring Routing 

Move any Engine routes from `lib/bcms_petstore/routes.rb` -> `config/routes`. Assume you have the following file:

```
# In lib/bcms_petstore/routes.rb
module Cms::Routes
  def routes_for_bcms_petstore
    namespace(:cms) do 
      content_blocks :pet_food
    end  
  end
end
```

Modify `config/routes.rb` to look like this, then delete `lib/bcms_petstore/routes.rb`.

```
BcmsPetstore::Engine.routes.draw do
   content_blocks :pet_food  
end
```

You don't need to namespace under cms anymore (Isolated engines automatically are namespaced under the engine name).


h2. Help! Something's not working

Upgrades can be tricky things, so here is a potential set of things you might need encounter while upgrading to make things work.

h3. While running tests, I get NoMethodError: undefined method `mock' for ...

This may happen if you are using mocha for your tests. Mocha needs to be loaded after the testing library. Make sure the following is in your Gemfile.

```
# Gemfile
# Delays loading of mocha until later
gem "mocha", :group => :test, :require=>false
```
Then edit your test_helper.rb like so:
```
# test/test_helper.rb
# Must be the last statement in the file.
require 'mocha'
```

h3. Unknown constants for Cms classes

This will probably show up as an error that looks like this: 
```
<top (required)>: uninitialized constant Page (NameError)
```

In this case, your engine can't load a class from BrowserCMS. The issue is caused by the fact that many of BrowserCMS's classes are located in app/models, app/controllers, etc. These classes aren't loaded when the browsercms gem is required, but later by rails. The solution is to delay requiring any files in your module that depend on a BrowserCMS class. You can do this by adding the following to your Engine.

```
require 'browsercms'

module BcmsYourModule
  class Engine < Rails::Engine
    include Cms::Module
    # Wait until Rails loads browsercms/apps directories.
    initializer "bcms_your_module.require_classes" do
      require 'bcms_your_module/some_file_referencing_cms_classes'
    end
  end
end
```

