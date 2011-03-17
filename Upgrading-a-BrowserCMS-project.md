This page covers how to upgrade from BrowserCMS 3.1.x to 3.3.x, which also involves upgrading to Rails 3, so its a bit more involved. For info on upgrading from 3.0.x to 3.1.x, see this page [[Upgrading to 3.1.x]]

# Overview

Here's what steps are generally required to upgrade to Rails 3/Bcms 3.3

* Ensure clean working directory (since reverting may be needed)
* Detect and fix any custom code that's not Rails 3 ready (using rails-upgrade)
* Run the `bcms-upgrade project` tool
* Test 

## Upgrade custom code

See [[http://omgbloglol.com/post/364624593/rails-upgrade-is-now-an-official-plugin]] for more details. Run `rake rails:upgrade:check` to see what you might need to change. The difficultly will depending on how many custom code you have. The goals here are:

* Fix the config/routes.rb file

Many of the 'missing' files (like Gemfile) will be handled the bcms-upgrade.
