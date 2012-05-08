## Prerequisites

1. This guide assumes you are upgrading a BrowserCMS project to 3.5.x from 3.4.x. (See below for links to older versions).
1. It assumes the project is currently running on Rails 3.1 and will be updated to Rails 3.2 as part of this process.
1. The project being managed using Git (or other SCM)

### Preparation

One of the biggest changes in 3.5.x is that Paperclip is now used for Attachments (files uploaded into the CMS). As part of this upgrade, the uploaded files and their mapping in the database will be altered to move attachments to new folders. It is **critical** that before starting this upgrade you have:

1. A backup of the database
1. A backup of the uploads directory

The latter can be probably be done via: `mkdir tmp/uploads-backup && cp tmp/uploads/* tmp/uploads-backup` on OSX/Linux.

### Test in development/staging first

It's ideal to test these migrations on a copy of the database, with a matching copy of the uploads directory first. This will allow you to compare files to make sure they exist and are displaying correctly after the migrations run.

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

Similar to previous updates, this will add new seeds/migrations to the project.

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

### 4. Migrate and test

Run the migrations using `rake db:migrate` then heavily test any content that has an attachment, especially your custom blocks. As part of the migration, files will be moved from their old location, something like YYYY/DD/MM/GUID to something more like 000/000/001/original/GUID (using Paperclip's ID partition strategy).

Be sure to test older versions of models as well, to ensure their file data is correct.

### 5. Cleanup

Once you have verified all your files work correctly, its a good idea to 'cleanup' the old columns/file data. For safety of upgrading and debugging of unexpected issues, the migrations generated for 3.5.x do not remove old column data. So you need to remove it by adding a new migration. Run the following command:

```
$ rails g migration cleanup_attachments_for_3_5_x
```

Then add the following lines to it, including one for any custom blocks that had attachments.

```
require 'cms/upgrades/v3_5_0'
class CleanupAttachmentsFor35x < ActiveRecord::Migration
  def change
    # This is for our project's custom block
    cleanup_attachment_columns(NewsArticle)

    # These are for the core cms models
    cleanup_attachment_columns_for_core_cms
    cleanup_attachments_file_location

    # This will delete the old uploads/[2009/2010/2011/2012] directories.
    cleanup_attachment_file_storage
  end
end
```

Again, test and verify things work correctly.

## Instructions for Older Versions

If you need instructions for how to upgrade earlier versions of BrowserCMS, see the following list:

* [Upgrading to 3.4.x from 3.3.x](Upgrading-to-3.4.x-from-3.3.x)
* [Upgrading to 3.3.3 from 3.3.x](Upgrading-to-3.3.3-from-3.3.x)
* [Upgrading to 3.3.x from 3.1.x (aka Rails 2 to Rails 3)](Upgrading-to-3.3.x-from-3.1.x)
* [Upgrading to 3.1.5 (from 3.1.x)](Upgrading-to-3.1.5)
* [Upgrading to 3.1.x (from earlier versions)](Upgrading-to-3.1.x)

## Troubleshooting