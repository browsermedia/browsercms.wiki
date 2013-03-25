h2. Drupal Practices

Drupal set up is very different from a BrowserCms or any other custom web application. Usually it is just a  standard core code unzipped on the server, many times it doesn't require use of a version system. All development is done through the user interface and saved into the data base. So basically the website IS a database. Any projects that we host are regularly backed up by our genius system administrator. But when we do not host the application we do not have control of what happens.  

To prevent us from loosing drupal sites that are not hosted by us lets do  do the following:

# When development starts Jacob will set up a cron task on the server to regularly back the db during the development. The back up will be saved on one of our servers. To set up a cron task we will need root permissions for the client's server. 

# When development is finished and site goes live the final db back up will be saved into version control system.

# Any customizations to the core code have to be submitted to the version control, the project in version control needs to be created at the moment developer starts customizing or adding the code.

# While front end developers work on the project they may need direct access to the server and database. They do NOT need a root access, and have to never use ROOT access for any operations on the server. Only system administrator needs a root access.

h3. Project Managers 

# Needs to ask a client for a server/ db root access.
# Need to make sure our system admin set up a db back up cron task to run during the development process. 
# Need to ask system admin (or a client) for a separate not root username to be used by developers. 
# Need to make sure of any custom code is done it's in a version control.
# Need to make sure the final db back up (when site goes live) is in version control.