BrowserCMS **v3.5** allows any page to be served in a mobile optimized format for specific mobile devices. Pages can have mobile optimized templates that can reduce their download weight and layout for reduced screen/bandwidth platforms.

It's worth noting, that some features will not work in production unless you are using Apache/mod_rewrite and can configure subdomains/redirects to handle automatically redirecting users to specific subsites.

## Setup

Things you will need to do:

* Create Mobile templates
* Configure the Production server with a m. subdomain.
* (Optional) Configure the Cache directories

### 1. Create Mobile Templates

For each page template, you can create a parrallel mobile version. Assuming I had a template `app/views/layouts/template/subpage.html.erb`, I can create a mobile version of this template like so:

```
$ rails g cms:template subpage --mobile
```

Then edit the generate file accordingly. Once a page has mobile template, the 'View as Mobile?' toggle will appear on the toolbar.

### 2. Configure the production server with an m. subdomain

Working locally, we recommending a server like Pow that can automatically handle subdomains. In production though, you will need to set up a m. subdomain. See [[Configuring a Mobile Subdomain for Apache]] for details on how to do this.

### 3. Configuring the Cache Directories

By default, there are two separate cache directories for both full page and mobile versions of the site, with reasonable defaults. To change where BrowserCMS writes out its mobile and/or full page cache, you can specify new locations via:
```
# config/environments/production.rb
YourSite::Application.configure do
  config.cms.mobile_cache_directory = File.join(Rails.root, 'public', 'cache' 'mobile-site')
  config.cms.page_cache_directory = File.join(Rails.root, 'public', 'cache', 'desktop')
end
```