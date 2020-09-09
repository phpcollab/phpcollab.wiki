## Upgrade Steps
* Download the latest release from https://github.com/phpcollab/phpcollab/releases/latest
* Extract the files to a folder on your local computer
* Download a copy of your `includes/settings.php` file to your local computer
* Make a backup of your `includes/settings.php` file on your server:
```
cp includes/settings.php includes/settings.bak.php
```
* Edit the `includes/settings.php` file and change the following code to match the version you downloaded
```php
# PhpCollab version
$version = "x.x.x";
```
example:
```php
# PhpCollab version
$version = "2.8.0";
```
* Uploaded all of the files to your server
* Visit your site and confirm everything is working properly

### Recommended step:
* Delete the `installation/` folder.  This can be done prior to uploading to your server.  This folder is **only** needed for new installs




