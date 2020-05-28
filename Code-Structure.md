The structure of the code follows some Boilerplate code <https://github.com/DevinVinson/WordPress-Plugin-Boilerplate> and had some more ideas taken from an example plugin based on that boilerplate <https://github.com/slushman/now-hiring> which allows jobs to be posted on a website.

​# Top directory

​## croquet-match-report.php

main file which contains a specially formatted comment to identify it to WordPress as a plugin. It registers code to be executed when the plugin is activated and deactivated and “requires”  includes/class-croquet-match-report.php which is the main class that defines internationalization, admin-specific hooks, and public-facing site hooks

​## uninstall.php

