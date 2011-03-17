This page covers how to upgrade from BrowserCMS 3.1.x to 3.3.x, which also involves upgrading to Rails 3, so its a bit more involved. For info on upgrading from 3.0.x to 3.1.x, see this page [[Upgrading to 3.1.x]]

## Overview

Here's what steps are generally required to upgrade to Rails 3/Bcms 3.3

* Ensure clean working directory (since reverting may be needed)
* Detect and fix any custom code that's not Rails 3 ready (using rails-upgrade)
* Run the `bcms-upgrade project` tool
* Test 

### Upgrade custom code

See [[http://omgbloglol.com/post/364624593/rails-upgrade-is-now-an-official-plugin]] for more details. Run `rake rails:upgrade:check` to see what you might need to change. The difficultly will depending on how many custom code you have. 
Steps:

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

