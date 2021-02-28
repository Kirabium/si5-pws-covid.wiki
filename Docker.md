# Docker

### Worked on by Virgile-Giovanni Fantauzzi

To avoid any problems with operating system and versions we use a docker image to run the mongoDB and server. That way the server is run in the save environment no matter the machine. A simple _docker-compose.yml_ file permits to launch the server from the root directory.

Simply run `docker-compose build` to build the docker image and `docker-compose up` 