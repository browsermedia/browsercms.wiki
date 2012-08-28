Here is a look at what is being planned for the future releases of BrowserCMS.

## v4.0

* **UI Redesign/Simplification** - Streamline the UI to make it more efficient (for users) and more moddable (for developers). This may involve using a CSS framework like Twitter Bootstrap as the underlying foundation.
* **[Improved In-context editing](In-Context-Editing---Research)** - Improve the efficiency of content editing
* **Streamlined Forms** - Replace the existing custom form UI with some like SimpleForm/Formtastic, to allow for more dynamic creation of blocks/UI elements.
* **Better Templating through UI** - Improve the experience of developing templates through the UI (i.e. versioning, an editor,etc)
* **Improved Content UI** - This may take the form of either allowing users to define content types via the UI (on the fly) and/or streamlining how content blocks are added to the site (i.e. adding News Articles directly to the Sitemap).
* **Improved Security** - Reduce chance of vulnerability by restricting/removing ERB templates via UI.
* **Enforce table prefixes** - Ensure all CMS tables use cms_ regardless of whether they are in a rails app or not. Configurability adds complexity and bugs for no value.
* **[[Improve Content API]]**
* Infinite paging (for content library)
* Improved portlet API - Reduce the need to define as many portlets for simple lists and/or single blocks.

## New/Improved Modules

* News - Member Protected news
* Sitemap - Show custom content (events, news) in sitemap

## 1. Custom Authentication
Spree folks have been doing work here: http://ryanbigg.com/spree-guides/authentication.html

## 2. Other Ideas

* Integrated Web Analytics
* Content Importers
* Postgres -> HStore?

## 3. Module Improvements

* Better seed data handling
* Page Routes as Controllers (less DB tediousness)
* allow :guest, :only => [:action_name]
* Standard model security (exmaple: Blog module requires custom work)
* Standards custom templates (Blog module requires custom work)
* Standardize testing framework