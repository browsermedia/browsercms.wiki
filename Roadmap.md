Here is a look at what is being planned for the future releases of BrowserCMS.

## v4.0

* **UI Redesign/Simplification** - Streamline the UI to make it more efficient (for users) and more moddable (for developers). This may involve using a CSS framework like Twitter Bootstrap as the underlying foundation.
* **Improved In context editing** - Improve the efficiency of content editing
* **Streamlined Forms** - Replace the existing custom form UI with some like SimpleForm/Formtastic, to allow for more dynamic creation of blocks/UI elements.
* **Better Templating through UI** - Improve the experience of developing templates through the UI (i.e. versioning, an editor,etc)
* **Improved Content API** - This may take the form of either allowing users to define content types via the UI (on the fly) and/or streamlining how content blocks are added to the site (i.e. adding News Articles directly to the Sitemap).
* **Improved Security** - Reduce chance of vulnerability by restricting/removing ERB templates via UI.
* **Enforce table prefixes** - Ensure all CMS tables use cms_ regardless of whether they are in a rails app or not. Configurability adds complexity and bugs for no value.

### 1. In Context Editing

There are some interesting discussions about in context editing going on in the drupal community right now with the 'Spark' project that are worth following:

* http://drupal.org/node/1510532
* http://groups.drupal.org/node/227543
* https://docs.google.com/document/d/1tP8Hvs7qYOTK5ho6kbZ6IYJrqS9Rn9jisMv_H92e7eU/edit?pli=1
* http://drupal.org/node/1580210

### 2. Custom Authentication

Spree folks have been doing work here: http://ryanbigg.com/spree-guides/authentication.html