New Installation
----------------

````php
$ composer create-project sulu/sulu-standard sulu-standard-dm dev-feature/refactoring -s dev
$ cd sulu-standard-dm
$ cp app/Resources/webspaces/sulu-io.xml.dist app/Resources/webspaces/sulu-io.xml
$ cp app/Resources/pages/default.xml.dist app/Resources/pages/default.xml
$ cp app/Resources/pages/overview.xml.dist app/Resources/pages/overview.xml
$ ./app/console sulu:build dev
````
