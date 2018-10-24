There are a rich set of tests for the server (the PHP code), which run using phpunit.  We run these automatically using Travis [here](https://travis-ci.com/Freegle/iznik-server).  This also collects code coverage via Coveralls [here](https://coveralls.io/github/Freegle/iznik-server).

You can run the UT on Docker.  You'll need to SSH in to the container and do this:

`cd /var/www/iznik/scripts/cron`
`nohup php background.php &`

Then you can run from the command line: 

`/usr/bin/php /var/www/iznik/composer/vendor/phpunit/phpunit/phpunit --no-configuration /var/www/iznik/test/ut/php`

Or you can run specific tests:

`/usr/bin/php /var/www/iznik/composer/vendor/phpunit/phpunit/phpunit --no-configuration --filter "/(::testConversation)( .*)?$/" chatMessagesAPITest /var/www/iznik/test/ut/php/api/chatMessagesTest.php`

You can also run these from an IDE, e.g. PhpStorm.  