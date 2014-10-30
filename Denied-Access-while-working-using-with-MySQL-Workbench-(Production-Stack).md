Maybe you’re ready to work with MySQL Workbench and need to query a certain schema. You get some error message that says that your permission has been denied access. Your permission to the schema you need, can be restored enabling you to get back to work.  This article at _**StackOverflow**_ highlights certain steps necessary to restore permission to a denied access schema : http://stackoverflow.com/questions/6445917/connect-failed-access-denied-for-user-rootlocalhost-using-password-yes . Below are steps taken to restore access to the '_edxapp_' database in the event that it’s access is denied.

login with root username
* mysql -u root -p -h localhost

Grant privileges for admin user for this database
* GRANT ALL PRIVILEGES ON edxapp.* TO 'admin'@'localhost';

After performing these commands the ‘admin’ user was granted permissions to the ‘edxapp’ schema.
