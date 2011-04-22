# Roadmap 

Planning for the next steps (3.3 and 3.4)

1. Poll community about moving guides to the Github wiki. It would allow for more direct participation, as well as a tighter editing cycle. Create redirects from old guides.
1. Intent: Focus on increasing developer adoption
1. * Easier are more rails like starting experience (CLI app vs Application Templates)
1. * Allowing for bcms to be used as a drop in CMS would probably be more approachable and relevant to more Rails programmers.
1. * Make creating new modules much easier. It should be as easy to create a module as it is to customize the CMS.
1. * Do necessary steps to allow for a public demo. (Liquid templates, disabling portlets)
1. * Make it easier to host on shared hosting (subdomain) and/or Heroku.
1. Put together more clear project intent about what the project should do (Make commits easier)


## Principles of BrowserCMS

I want to layout some core principles that will guide where BrowserCMS should go. Here are some rough ideas for that...

1. Theming - Developers who are familiar with HTML and CSS should find it very easy to create custom themes for sites. They shouldn't have to know too many 'BrowserCMS-isms' to get started.
1. Efficiency - Rails Programmers should immediately productive when creating new modules or customizing sites for clients.

## Misc Ideas

* How can we reduce the number of portlets required for a module. For instance, in bcms_news there is a 'Recent News' and 'News Archives' portlet which differ mainly by their params and views. Could these be combined if they had a 'view selector' (i.e. Flat List vs Grouped by Month?)
* An 'Annoucements' modules - Every blog post might also have a twitter post and/or a post to the mailing list. This is currently duplication, when the blog should be the primary source.
* Moving content between servers - I would be nice be able to generate content locally, have it create a migration, then be able to cap deploy:migrations to a staging or production server.
* Group Types aren't really more useful than a String.
* Need a cms_check_box_group widget (with check_all, check_none)
* Permission Sets - As permissions get more granular (i.e. Create Html, Delete Events), we should add the concept of 'Permissions Sets' that could group up useful permission to limit the checkbox nightmare that might otherwise arise. Provide a way to 'dig in' set when assigning them to a group.
* Make Block#save work exactly like AR, so coding APIs is more consistent with AR [I.e. Published is default state). UI can still default to making blocks save in draft mode.
* Make it easy to create factories (factory_girl) for content types.