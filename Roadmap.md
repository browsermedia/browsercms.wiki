Here is a look at what is being planned for the future releases of BrowserCMS.

## v3.5

* **Rails 3.2.x** - Be compatible with the latest version of Rails.
* **Paperclip Based Assets** - Replace the existing 'custom' file upload behavior with one that uses Paperclip. Allow blocks to have more than one attachment.
* **Mobile Templates** - Allow developers to define optional mobile templates for pages that can be shown to mobile devices.
* **Faster Files** - Take advantage of X-Sendfile (if possible) to speed up sending uploaded CMS files.
* **Browser Compatibility Testing** - Ensure compatibility with latest versions of Chrome/IE 9/Firefox/Safari. IE 9 probably needs the most works.
* **Work on Heroku** - Cause really, its about time I figured this out.

## v4.0

While planning more than one version out is a bit speculative, here are some big initiatives we are considering for 4.0.

* **UI Redesign/Simplification** - Streamline the UI to make it more efficient (for users) and more moddable (for developers). This may involve using a CSS framework like Twitter Bootstrap as the underlying foundation.
* **Improved In context editing** - Improve the efficiency of content editing
* **Streamlined Forms** - Replace the existing custom form UI with some like SimpleForm/Formtastic, to allow for more dynamic creation of blocks/UI elements.
* **Better Templating through UI** - Improve the experience of developing templates through the UI (i.e. versioning, an editor,etc)
* **Improved Content API** - This may take the form of either allowing users to define content types via the UI (on the fly) and/or streamlining how content blocks are added to the site (i.e. adding News Articles directly to the Sitemap).
* **Improved Security** - Reduce chance of vulnerability by restricting/removing ERB templates via UI.


