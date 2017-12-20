There are a rich set of tests for the server (the PHP code), which run using phpunit.  I've not run them in this setup yet.

I (Edward) use PhpStorm and the integrated test runner within that.  They should be runnable from the command line; please add instructions if you do that.

Some of these tests lazily assume the presence of some data in the DB, but can be improved to avoid doing so.  This means those tests will fail.
