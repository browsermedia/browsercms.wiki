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

Then make any necessary edits to 'mobilize' it (i.e. remove sidebars, image, etc).  Once a page has mobile template, the 'View as Mobile?' toggle will appear on the toolbar. This will allow you see change between the mobile and desktop templates.

### 1a. Add Full/Mobile Site links

In production, the site should configured to automatically redirect users on mobile devices to the mobile subdomain. However, they may still want to visit the full site. To do this, you can add links to your mobile/full site template toggle between the two sites with the following helpers:

```
<%= link_to "See the Full Site", full_site_url %>
<%= link_to "See the Mobile Site", mobile_site_url %>
```

Note that to work, these require configuration at the Web Server layer (i.e. Apache) to handle setting cookies (see Configuring Apache below).

### 2. Configure the production server with an m. subdomain

Working locally, we recommending a server like Pow (see Setting up Pow below) that can automatically handle subdomains. In production though, you will need to set up a m. subdomain. See [[Configuring a Mobile Subdomain for Apache]] for details on how to do this.

### 3. Configuring the Cache Directories

By default, there are two separate cache directories for both full page and mobile versions of the site, with reasonable defaults. To change where BrowserCMS writes out its mobile and/or full page cache, you can specify new locations via:

```
# config/environments/production.rb
YourSite::Application.configure do
  config.cms.mobile_cache_directory = File.join(Rails.root, 'public', 'cache' 'mobile-site')
  config.cms.page_cache_directory = File.join(Rails.root, 'public', 'cache', 'desktop')
end
```

### 4. Testing in Development

Using webrick (or other Rails servers) locally in development, you will be able to develop and test mobile templates. However, the mobile subdomains will not work. To enable those, you have two options:

#### 4a. Use Pow

Working in development requires subdomains to be enabled locally. If you [set up POW](http://pow.cx/), you can use the basic subdomains.

Steps:

```
$ gem install powder
$ cd your_project
$ powder link
```

This will make the following subdomains available for testing.

- m.your-project.dev
- www.your-project.dev
- cms.your-project.dev

#### 4b. Use Apache/Passenger

Using POW will not enable Agent Redirection, since that is configured via Apache. To completely adequately test this, you will need to enable Apache/Passenger and configure the virtual hosts as [documented here](https://github.com/browsermedia/bcms_mobile/wiki/Configuring-Apache). On OSX, you can can create a new file called /private/etc/apache2/other/bcms_mobile.conf . This [page here](https://github.com/browsermedia/bcms_mobile/wiki/Developing-bcms_mobile) has a sample configuration file

To get configuration right, need Apache/Passenger so you can fool around with Apache specific rewrite rules. See these instructions for setting up Passenger on OSX.

- http://www.robbyonrails.com/articles/2009/02/11/switch-to-passenger-mod_rails-in-development-on-osx-in-less-than-7-minutes-or-your-money-back
- http://www.fngtps.com/2008/using-passenger-on-osx-for-rails-development/