# Prerequisites

First install [Docker](https://www.docker.com/) if you don't already have it.

# Running the container

To build the Docker container:
* `cd` to the `install/` folder
* `docker build --no-cache -t iznik:dev ./` to build the container. 
* `docker run --restart unless-stopped -dit -p 1022:22 --name iznik-server iznik:dev` to start the container
* `docker ps` to check the container is running
* `docker stop <container name>` to, well, stop it.

Building the container checks out the code from github, so it will be up to date.

We could build these on Travis and share them in a repository.  We don't yet.  

# Accessing the container

To access the container:
* `ssh` to port `1022` using `root`/`password`, or
* `docker exec -it iznik-server bash` (to get access directly)

# Test Config

* There is a single test group, centred on Edinburgh.  
* There's a single valid postcode, EH3 6SS, which is in that area.
* There's a test user with an email of `test@test.com` and a password of `freegle`.

# Profiling

If you want to profile, put this in /etc/php/7.2/cli/conf.d/20-xdebug.ini:

`zend_extension=xdebug.so`
`xdebug.remote_enable=1`
`xdebug.profiler_enable=1`
`xdebug.remote_port=9000`
`xdebug.remote_host=host.docker.internal`
`xdebug.remote_autostart=1`
`xdebug.profiler_output_dir="/tmp/profile"`

You'll then get cachegrind files in /tmp/profile which you can analyse.  You can copy these to your host machine:

`docker cp <container id>:/tmp/profile/ .`

# Using with the client

(Next bit not working yet)

If you are doing client-side development too, then you can point your client at this by running:

`npm run dev:fddock`

or

`npm run dev:mtdock`

# Notes / Restrictions

A few things to note:
* Much of the UT uses the GeoIP database.  This now needs a user/key to access.  Get a copy and put GeoLite2-Country.mmdb in /var/lib/GeoIP.
* This server is HTTP only, no SSL.  Some of the code (e.g. user profiles) assumes HTTPS and so those won't load.  TODO.
* I've tested that I can log in, and post something to the newsfeed.  That's all so far.  Expect problems.
* I've not tested the ModTools moderation interface in this setup yet.  Please don't use it.
* This is a stripped down version of what's present on the live servers.  Key differences:
** Single server set up.
** No email MTA installed - we don't want to send out mail by mistake.
** No monit or supervisor to keep components up - if in doubt, restart the container.
** Long-poll notifications don't work, e.g. for new chat messages.  So if using the client you will need to refresh the
page to pick up changes.