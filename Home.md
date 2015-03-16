# Tips and Tricks

## All versions
> Make sure that your web server has write access to the following files and directories:

Means that the files from this list can not be changed by PHP. Change the owner for all files from this list to **www-data** or user that is used to run your web server.

## ownCloud 8.x
Blank page means that you have some apps from previous installation that are not compatible with OC8. Start with moving **contacts** and **calendar** app outside of your apps directory


## ownCloud 7.x
Requires **allow_url_fopen = On** in **php.ini**
Otherwise a yellow baloon is not shown at the top and Updater always says 'Up to date'

For versions 7.0 - 7.0.2 it is highly recommended to replace shipped Updater with the latest stable7: https://github.com/owncloud/updater/archive/stable7.zip as this version is more timeout-proof.

