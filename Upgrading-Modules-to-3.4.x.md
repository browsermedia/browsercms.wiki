BrowserCMS 3.4.x will be compatible with Rails 3.1.x. In order to use existing modules with this version of browsercms, they also need to be upgraded to work against browsercms 3.4.x (and rails 3.1). To help simplify this process, we have updatedthe command line tool in the BrowserCMS gem, called @bcms-upgrade@. This tool can be run on an existing BrowserCMS 3.3.x module to upgrade it.

## A. What Changed in 3.4.x?

Here's the changes for 3.4.x that will affect modules.

* Asset Pipeline - Modules can now include their JS/HTML/CSS/Images via the Asset pipeline, which allows for improved code organization.
* Namespaced Classes - Nearly all the Core CMS classes are now namespaced under Cms::, which should allow BrowserCMS (and modules) to be added to other projects without namespacing conflicts. 

## B. How to Upgrade

First things first: *Check in* your module code. Upgrading a module is going to delete and alter a large number of files. This upgrade script assumes that the project is managed in Git, and will use Git to revert some files during the script.

Here's what you need to do inside your project's directory

```
$ gem install browsercms
$ bcms-upgrade upgrade
```

This will modify a whole bunch of files. From there, you will need to make some further tweaks, depending on how your module  works.

### C. Manual Edits

The examples below assume a module called 'bcms_petstore' wherever paths are used.

#### 1. Configuring Routing 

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

Not that you do not need to namespace under :cms anymore (Isolated engines automatically are namespaced under the engine name).

#### 2. Update the Gemspec

Review the gemspec and make sure it has:

* Correct dependencies (i.e. browsercms ~> 3.4.0)
* Packages the right files

## Help! Something's not working

Upgrades can be tricky things, so here is a potential set of things you might need encounter while upgrading to make things work.




