Server component of Quickstart Bootstrap consists of:
* Dockerize data container (by default PostgreSQL database)
* Java back-end which delivers it services throw API layer

# Setup Data Container
* Install Docker and Docker-Compose
* (optional) modify the _**docker-compose.yml**_ file in the main project folder _**quickstart-bootstrap-backend**_ if you want to modify docker image name, PostgreSQL mapped listening port ...
* Run the command to setup the PostgreSQL docker image and start it in the main project folder _**quickstart-bootstrap-backend**_<br><br>
`docker-compose up` <br><br>

# Setup Java back-end