## Score the Docker client
You will need the client which uses native containerization, as opposed to a VirtualBox layer.
This is always the case on Linux, but on Mac and Windows you need the Beta client (at least, in July 2016).
https://beta.docker.com

## Start the Docker client
Make sure the happy little whale is running in your task bar.

## Free the ports!
Make sure Apache / Nginx is not running on your local machine on port 80.
A `sudo apachectl stop` might be necessary.

## Starting up the Docker environment
* cd into to the project directory.
* Run `docker-compose up`, which will start up the virtual instances.
* Now you can run the site on http://localhost, or a custom hostname you defined in `/etc/hosts`, pointing to `127.0.0.1`.