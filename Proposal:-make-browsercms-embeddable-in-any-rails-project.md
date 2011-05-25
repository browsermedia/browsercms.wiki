# Make BrowserCMS Embeddable in any Rails project

**This is implemented and will appear in 3.4**

Allow Rails developers to easily drop the BrowserCMS gem into any project with minimal effort.

## Known things to fix

* All core code should be namespaced under Cms:: to avoid class conflicts with code in user projects.
* We may want to (optionally) prefix database tables with cms_ to avoid conflicts with existing table names.
* Possibly allow developers to set the 'table_name' on ActiveRecord objects, then have the migrations respect that. (Modify the migrations to grab the table name from the ActiveModel declarations)
* Update the command line tool to allow BrowserCMS to be installed into projects, and/or add a generator that handles it.

## Challenges

* *Authentication* - Existing applications may have User authentication (either admins or public users). Initial release may just have two pools of users, one for the rest of the app, another for the CMS. Later options might allow BrowserCMS to share users, or use the other authentication system.

### How to Cherry pick

``` bash
git fetch git://github.com/user/project.git
git cherry-pick <SHA-COMMIT-ID>
```

Automatic cherry-pick failed.  After resolving the conflicts,
mark the corrected paths with 'git add <paths>' or 'git rm <paths>' and commit the result.
When commiting, use the option '-c d9cbc47' to retain authorship and message.

### Starting over
``` 
git reset HEAD --hard
```

## Existing discussion references

* [Brian King's experiences](https://groups.google.com/forum/#!searchin/browsercms/namespace/browsercms/uwRxOpjX8sM/n3cV1KjZROoJ)
* [James Prior's Branch](https://github.com/jamesprior/browsercms) Has a number of namespacing related fixes to cherry pick.
* [Other embedable Ruby CMSs](http://stackoverflow.com/questions/3782988/simple-rails-3-cms-gem-plugin)
