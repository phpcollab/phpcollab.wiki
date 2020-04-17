# Fresh Install
- Download the [latest release](https://github.com/phpcollab/phpcollab/releases/latest) and extract
- Change into the 'phpcollab' folder
- rename "includes/settings_blank.php" to "includes/settings.php"
- Make the following writable by your web server: `includes/settings.php` file, `files/` folder, `logos_clients/` folder, and `logs/` folder.
- Create a new database "phpcollab", or use existing database
- Start at installation/setup.php
- Follow the installation screens

## Post Install Steps
- Delete installation/setup.php file after successful install
- Advanced users can manually edit the generated file "includes/settings.php"



# Developer Install
1. Clone repo
1. cd into repo directory
1. run `composer install`
1. Follow steps above
1. Setup web server to point to the repo directory
1. Launch site in browser