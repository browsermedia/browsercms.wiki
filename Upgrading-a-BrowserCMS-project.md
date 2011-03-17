This page covers how to upgrade from BrowserCMS 3.1.x to 3.3.x, which also involves upgrading to Rails 3, so its a bit more involved. For info on upgrading from 3.0.x to 3.1.x, see this page [[Upgrading to 3.1.x]]

## Overview

Here's what steps are generally required to upgrade to Rails 3/Bcms 3.3

* Getting Ready
* Detect and fix any custom code that's not Rails 3 ready (using rails-upgrade)
* Run the `bcms-upgrade project` tool
* Test 

### Getting Ready

Ensure your project clean working directory (since reverting may be needed). Make sure your data is backed up. Doing this is in a branch is advised as well. RVM is helpful for this as well, since you need to have both Rails 2.x and Rails 3.x and be able to switch between them. Using RVM gemsets will be helpful.

This process will work best if the project is stored in Git, as the removing of files will be both safer and not require svn rm commands to remove files.

### Upgrade custom code

In your Rails 2 gemset, install the rails-upgrade plugin.  See [[http://omgbloglol.com/post/364624593/rails-upgrade-is-now-an-official-plugin]] for more details. Run `rake rails:upgrade:check` to see what you might need to change. The difficultly will depending on how many custom code you have. 

#### Steps:

```
rake rails:upgrade:gems >> Gemfile
```

* Edit Gemfile to remove invalid lines and update the version of rails.
* Set browsercms version to 3.3.0
* Edit the config/routes.rb to use the new syntax. 

```
# Before:
ActionController::Routing::Routes.draw do |map|
  map.namespace('cms') {|cms| cms.content_blocks :some_block }
  map.routes_for_bcms_blog
  map.routes_for_browser_cms
end

# After:
AppName::Application.routes.draw do
  namespace('cms') { content_blocks :some_block }
  routes_for_bcms_blog
  routes_for_browser_cms
end
```

* Check the above changes in.
* Switch to your rails 3 gemset (rvm @rails3)
* From inside the project, run `rails new . -f` to force generate a skeleton rails 3 application on top of your existing app.
* Revert the following files:
** config/database.yml
** config/routes.rb
* Delete the following files:
** public/index.html
* Run `bcms-upgrade project`. This will remove all BrowserCMS 3.1.x specific files from the project.