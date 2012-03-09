## Prerequisites

* This guide is valid for BrowserCMS 3.4.0 or later.
* You have installed the BrowserCMS gem as detailed in the Getting Started Guide
* You have an existing Rails project (3.1.x) that you want to add BrowserCMS to.

## Getting Starting

BrowserCMS is designed as a mountable engine, which means it can be added to existing Rails applications. From within your rails project, run the following:

```
$ bcms install
$ rake db:install 
```

The `db:install` command will run both `db:migrate` and run `db:seed`, so depending on whether your projects has existing data in db/seeds.rb already, you may need to manually run the following tasks instead of `db:install`:

```
$ rake db:migrate
$ rake db:seed:browsercms # This will seed ONLY the browsercms data (not db/seeds.rb)
```

### Getting Started

After you log in at /cms, you will end up being redirected to /, which is probably NOT the homepage of the CMS. To access the CMS UI, enter /cms/sitemap into your URL bar.

## Configuration

At this point, you will have BrowserCMS and your application coexisting, but there are some likely configuration you will want to do:

### Which homepage?

By default, BrowserCMS will serve the home page (i.e. /) if there is no 'root' route in a project. This is handled as the last route in the project. There are few things in the CMS that key off the / route, including the 'BrowserCMS Logo' as well as logging.

You may want to add a Sitemap link to your Rails pages for your 'authorized' users, so they can access the CMS UI. Like so:

```
<%= link_to "CMS", cms.sitemap_path %>
```
