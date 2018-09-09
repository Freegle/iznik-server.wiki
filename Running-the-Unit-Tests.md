There are a rich set of tests for the server (the PHP code), which run using phpunit.  We run these automatically using Travis [here](https://travis-ci.com/Freegle/iznik-server).  This also collects code coverage via Coveralls [here](https://coveralls.io/github/Freegle/iznik-server).

I (Edward) use PhpStorm and the integrated test runner within that.  They are runnable from the command line within the container: 

`/usr/bin/php /var/www/iznik/composer/vendor/phpunit/phpunit/phpunit --no-configuration /var/www/iznik/test/ut/php`

Or you can run specific tests:

`/usr/bin/php /var/www/iznik/composer/vendor/phpunit/phpunit/phpunit --no-configuration --filter "/(::testConversation)( .*)?$/" chatMessagesAPITest /var/www/iznik/test/ut/php/api/chatMessagesTest.php`
