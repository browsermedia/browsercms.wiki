## Prerequisites

1. This guide assumes you are upgrading a BrowserCMS project to 3.5.x from 3.4.x. (See a list of instructions for older versions.
1. It assumes the project is currently running on Rails 3.1 and will be updated to Rails 3.2 as part of this process.
1. The project being managed using Git (or other SCM)

### Preparation

One of the biggest changes in 3.5.x is that Paperclip is now used for Attachments (files uploaded into the CMS). As part of this upgrade, the uploaded files and their mapping in the database will be altered to move attachments to new folders. It is **critical** that before starting this upgrade you have:

1. A backup of the database
1. A backup of the uploads directory

The latter can be probably be done via: `mkdir tmp/uploads-backup && cp tmp/uploads/* tmp/uploads-backup` on OSX/Linux.

## Instructions

### 1. Install the new BrowserCMS Gem

Ensure you have the correct version:

```
$ bcms -v
```

Should return `BrowserCMS 3.5.0` or some other 3.5.x version.

### 2. Run upgrade script

In your project, run the following script from the command line:

```
$ bcms upgrade # Type 'a' when prompted
```

### 3. Update custom blocks with attachment

If you have custom blocks that use attachments, you will need to fix them to use the new Attachments API. 

#### 3a. Generate a migration

First, generate migration to correct them using the following command:

```
$ rails g migration update_custom_attachments
```

Assume our custom block is called `NewsArticle`, edit the migration file do to contain the following:

```
# db/migrate/XXYYZZ_update_custom_attachments.rb
require 'cms/upgrades/v3_5_0'

class CleanupAttachments < ActiveRecord::Migration
  def change
     migrate_attachment_for(NewsArticle)
  end
end
```

#### 3b. Correct the model file

Next, update the model file to use the new attachment API. Again, assuming our block is called `NewsArticle` it should look like this:

```
class NewsArticle < ActiveRecord::Base
  acts_as_content_block
  has_attachment :file
end
```

You no longer use the `:belongs_to_attachment => true` syntax, but declare the attachment directly like a Paperclip attachment.

#### 4. Migrate and test

Run the migrations using `rake db:migrate` then heavily test any content that has an attachment, especially your custom blocks. As part of the migration, files will be moved from their old location, something like YYYY/DD/MM/GUID to something more like 000/000/001/original/GUID (using Paperclip's ID partition strategy).

Be sure to test older versions of models as well, to ensure their file data is correct.


## Instructions for Older Versions

If you need instructions for how to upgrade earlier versions of BrowserCMS, see the following list:

* [Upgrading to 3.4.x from 3.3.x](Upgrading-to-3.4.x-from-3.3.x)
* [Upgrading to 3.3.3 from 3.3.x](Upgrading-to-3.3.3-from-3.3.x)
* [Upgrading to 3.3.x from 3.1.x (aka Rails 2 to Rails 3)](Upgrading-to-3.3.x-from-3.1.x)
* [Upgrading to 3.1.5 (from 3.1.x)](Upgrading-to-3.1.5)
* [Upgrading to 3.1.x (from earlier versions)](Upgrading-to-3.1.x)

## Troubleshooting

### Custom Blocks

As part of this upgrade, a new migration will be generated to 'correct' any custom blocks in your project. Ensure you review `db/migrate/*_update_version_id_columns.rb` to ensure it's correcting the right tables.

### uninitialized constant Browsercms300::ContentTypeGroup

This issue may occur when running the rake `db:migrate` task, due to 'old' seed data that appears in migrations. The easiest solution is:

1. Delete all db/migrate/*_browsercms*.rb files
2. Run `rake cms:install:migrations` to regenerate up to date versions.
 
You may need to alter the timestamps of your custom CMS migrations to fix their order.

### uninitialized constant SomeNamespace::ContentType

Again, while running `rake db:migrate`. Review your project's migrations for its custom blocks, and change any statements that look like this:

```
# Old
ContentType.create!(:name => "Product", :group_name => "Product")

# to This
Cms::ContentType.create!(:name => "Product", :group_name => "Product")

```