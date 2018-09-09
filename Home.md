We welcome geeky people with open arms, as we (Freegle) are very short of them.

We have a Docker container which you can use for server-side development.  First install [Docker](https://www.docker.com/) if you don't already have it.

We will build these on Travis and share them in a repository.  We don't yet.  To build the Docker container yourself:
* `cd` to the `install/` folder
* `docker build -t "iznik:dev"` to build the container
* `docker run -dit -p 1022:22 -e STANDALONE=1 iznik:dev` to start the container
* `docker ps` to check the container is running and get its name
* `docker stop <container name>` to, well, stop it.

To access the container:
* `ssh` to port `1022` using `root`/`password`, or
* `docker exec -it <container name> bash` (to get access directly)

(Next bit not working yet)

The client is a separate project, iznik-client.  If you are doing client-side development too, then you can point your client at this by running:

`npm run dev:fddock`

or

`npm run dev:mtdock`
