The structure of the code follows some Boilerplate code <https://github.com/DevinVinson/WordPress-Plugin-Boilerplate> and had some more ideas taken from an example plugin based on that boilerplate <https://github.com/slushman/now-hiring> which allows jobs to be posted on a website.

# Top directory

## croquet-match-report.php
main file which contains a specially formatted comment to identify it to WordPress as a plugin. It registers code to be executed when the plugin is activated and deactivated and “requires”  includes/class-croquet-match-report.php which is the main class that defines internationalization, admin-specific hooks, and public-facing site hooks

## uninstall.php
cleans up the database before the plugin is deleted when a plugin is deleted from the dashboard. This is a “magic” filename.
# admin
## class-croquet-match-report-admin.php
this contains admin functionality which includes adding menus to the dashboard, defining custom types and creating functions for the various fields - each of which includes a file from admin/partials

## class-croquet-match-report-admin-metaboxes.php
This calls add_meta_box for each graphical element (such as a text box) to be added and says which post_type it is associated with and where it should appear and defines the call back to process the data entered there. A metabox may contain multiple graphical elements

# admin/partials
This contains files which are included from admin/class-croquet-match-report-admin.php and other files in this directory. They are php files though some could have been html. 
There are some matching croquet-match-report-admin-field-* showing the code to represent a field type in html. These are quite generic.
There are some matching croquet-match-report-admin-metabox-report* each one corresponding to one of the graphical elements in the add_meta_box call in admin/class-croquet-match-report-admin-metaboxes.php
The other three are for help, page settings and section messages
# admin/css
Contains css both laid out and minified
# admin/js
Contains js both laid out and minified. Some of it may not be in use at the moment.
# includes
## class-croquet-match-report.php 
the main class that defines internationalization, admin-specific hooks, and public-facing site hooks. It also instantiates an instance of each of Croquet_Match_Report_Admin and of Croquet_Match_Report_Admin_Metaboxes both of which are defined in the corresponding class file in the admin directory
## class-croquet-match-report-activator.php
Class with code to activate the plugin
## class-croquet-match-report-deactivator.php
Class with code to de-activates the plugin
​##​ class-croquet-match-report-i18n.php
## class-croquet-match-report-loader.php
## class-croquet-match-report-sanitize.php
## class-croquet-match-report-shared.php
## class-croquet-match-report-widget.php
## croquet-match-report-global-functions.php
# includes/partials
## croquet-match-report-display-widget.php
# languages
## croquet-match-report.pot
The pot file is currently empty.
