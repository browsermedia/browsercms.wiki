# Roadmap 

## For 3.4

1. [Clarify our vision to help your community fulfill its destiny](http://smarterware.org/7819/my-codeconf-talk-your-community-is-your-best-feature) - Define the project, project values
1. Intent: Focus on increasing developer adoption
1. * Allowing for bcms to be used as a drop in CMS would probably be more approachable and relevant to more Rails programmers.
1. * Make creating new modules much easier. It should be as easy to create a module as it is to customize the CMS.
1. * Do necessary steps to allow for a public demo. (Liquid templates, disabling portlets)
1. * Make it easier to host on shared hosting (subdomain) and/or Heroku.
1. Put together more clear project intent about what the project should do (Make commits easier)

## Project Values

1. Easy Theming - Developers who are familiar with HTML and CSS should find it very easy to create custom themes for sites. They shouldn't have to know too many 'BrowserCMS-isms' to get started.
1. Efficiency - Rails Programmers should immediately productive when creating new modules or customizing sites for clients.

## Possible Enhancements

* **Forking Templates** - Allow developers to store templates in the VCS (Git,SVN) for a project. Allow editors to 'fork' those templates via the UI to tweak things. Keeps the original copy, but allows for reverting to original (i.e. if a 'bug' was fixed')
* **Contact Form Module** - Easy out of the box contact form module would be great.
* **Become a User** - Allow admins to 'become' another user for all intents and purposes, to faciliate testing of user experience behavior without asking for passwords. Need to retain a way to 'revert' to yourself.
* **Modify Content Types** - Need a way to more easily add/edit/remove fields to existing content types for project. I.e. Starting with the 'News' modules, we want to add new field to a News item. 
* **Summarized Checkbox Widget** - Useful when there are a lot of possible choices, but either few or many selected. Shows a summary of what has been selected, with a button to click for more. Used for categories, permissions, visibility (I.e. public, hidden). Possible wordings: "Can see 'everything'", "All sections except A, B, C", "Can't access anything". 
* How can we reduce the number of portlets required for a module. For instance, in bcms_news there is a 'Recent News' and 'News Archives' portlet which differ mainly by their params and views. Could these be combined if they had a 'view selector' (i.e. Flat List vs Grouped by Month?)
* An 'Annoucements' modules - Every blog post might also have a twitter post and/or a post to the mailing list. This is currently duplication, when the blog should be the primary source.
* Moving content between servers - I would be nice be able to generate content locally, have it create a migration, then be able to cap deploy:migrations to a staging or production server.
* Group Types aren't really more useful than a String.
* Need a cms_check_box_group widget (with check_all, check_none)
* Permission Sets - As permissions get more granular (i.e. Create Html, Delete Events), we should add the concept of 'Permissions Sets' that could group up useful permission to limit the checkbox nightmare that might otherwise arise. Provide a way to 'dig in' set when assigning them to a group.
* Make Block#save work exactly like AR, so coding APIs is more consistent with AR [I.e. Published is default state). UI can still default to making blocks save in draft mode.
* Make it easy to create factories (factory_girl) for content types.
* "Google Page Speed"http://code.google.com/speed/page-speed/ Module
* CI Server for Project - Hudson, etc
* **FCKEditor** - Allow the following to be configured through the UI, Adding Styles, choosing buttons to appear. Also, automatically pick up the site/themes stylesheets (requires [[Proposal : Improved Theming]] to work.)
* **CK Editor** - Make linkpicker for CKEditor work, which would allow us to deprecate the FCKEditor module.