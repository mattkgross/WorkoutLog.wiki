# Setup Guide
This guide will quickly and easily guide you through setting up this site on your own server.

## Prerequisites
* Apache
* PHP
* MySQL
* Basic Web Knowledge

## Setting Up The Files
As specified in the prerequisites, your web server must be running some version of a WAMP or LAMP. Without these sources, the site will not function properly.

Start by downloading the latest stable release of this tool [here](../releases). Unzip the downloaded files. Upload them to the root of your website.

*For advanced users: Upload the files to the directory on your server that you wish to be the working directory of the workout log (in the event that you don't want this to be your home).*

Your files are now ready to go!

## Setting Up The Database
In the source files, you will see a file named `workout.sql`. This file contains the schema for the database architecture of the Workout Logger tool. In your database manager tool (this could be PhpMyAdmin, MySQL Workbench, or your host's online database management tool), create a new database named `workout`. Import the sql file into the new database. That's it! Everything should now be set up!

*Note: If you are not deploying this tool to localhost or Windows Azure, you will need to edit `headers/mysql.php` to add the proper connection string for your database.*

## Setting Up PHP Extensions
If you want the file upload feature to function for your website for workouts and plays, it is essential that you enable the `fileinfo` extension for PHP. For a tutorial on how to do this using EasyPHP, visit [this video](http://www.youtube.com/watch?v=KIq85Eq28PM).

For Windows Azure, I am still having difficulties getting this extension working. Keep a watch on [this thread](https://stackoverflow.com/questions/23352228/installing-php-fileinfo-extension-on-azure) - I'll keep it up to date.

For other environments, this should be pretty similar to EasyPHP. Google is your friend!

## Final Notes
I really hope this tool proves to be useful to you and your team! If you run into any problems, always feel free to [drop me a line](http://www.mattkgross.com/contact.php).