This page describes the technologies which we use.  It will help you understand which parts of the project you may be able to contribute to.  

The server code is written in PHP, accessed via a RESTful API.  This is partly because it is very widely used, partly because it is excellent for performance and scalability, and partly because there is a large amount of open source components which we can reuse.  If it's good enough for Facebook, it's good enough for us.

We don't use a PHP framework; insert religious war here.

A typical server flow is:
* We enter api.php and route to the appropriate API call.
* The API instantiates base classes from include/ to meet the request.  
* We encode up the response in JSON and return.

DB access generally happens from the classes rather than the API module.  We have a wrapper round PDO to provide better resilience to DB failures; api.php can also retry a request if an exception is thrown.

# 3rd-party Server components

Our systems run on Ubuntu (currently 18.04 LTS).  

These are the key components we use:
* [nginx](www.nginx.com) as our web server, because it scales properly.
* [hhvm](hhvm.com) as our PHP interpreter, because it has much better scalability and performance than PHP (though we've not tried PHP 7 yet).
* [redis](redis.io) as a cache, primarily of DB operations.  This is particularly useful when the DB is not colocated with the web server.
* beanstalk to background slow operations out of the user-facing code, to improve apparent performance.
* [Percona](percona.com) as our DB.  This is a MySQL variant; the key reason we use it is because it includes multi-master clustering, which lets us (try to!) provide a highly available system, especially when dealing with backup or maintenance operations.  We previously used a master/slave replication approach, which was a nightmare and a SPOF.
* We use [postfix](www.postfix.org) and [exim4](www.exim.org) as mail servers.  Obviously that's silly; we started with exim, and found that it struggled for our bulk mail purposes, so we introduced postfix for that - but haven't replaced exim elsewhere yet.  So postfix is used for outgoing bulk mail, and exim is used for incoming mail or servers which send little email.