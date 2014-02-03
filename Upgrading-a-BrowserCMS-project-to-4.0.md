## Prerequisites

Projects must first be upgrade to 3.5.4 or later. Owing to how migrations are handled, its isn't possible to upgrade directly to 4.0.

## Steps

### 1. Update the Gemfile

Use the correct version of BrowserCMS, remove any version # references to Rails and Rails related dependencies (i.e. sass-rails, coffee-rails, etc)

```
gem "browsercms", "4.0.0.alpha"
# gem "rails", "3.2.5"
gem 'sass-rails'
gem 'uglifier'
```

Then run `bundle update`.

### 2. Add migrations

Run `rake cms:install:migrations`