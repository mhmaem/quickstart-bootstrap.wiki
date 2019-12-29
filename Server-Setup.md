Server component of Quickstart Bootstrap consists of:
* Dockerize data container (by default PostgreSQL database)
* Java back-end which delivers it services throw API layer
As backend is built mainly in Java, you need to assure there is JDK 8-11 installed

# Setup Data Container
* Install Docker and Docker-Compose
* (optional) modify the _**docker-compose.yml**_ file in the main project folder _**quickstart-bootstrap-backend**_ if you want to modify docker image name, PostgreSQL mapped listening port ...
* Run the command to setup the PostgreSQL docker image and start it in the main project folder _**quickstart-bootstrap-backend**_<br><br>
`docker-compose up` <br><br>

# Setup Java back-end
* (optional) modify the _**application.properties**_ file in the folder _**quickstart-bootstrap/quickstart-bootstrap-backend/src/main/resources/**_ if you want to change the backend configurations (changes of this file must reflect changes in the _**docker-compose.yml**_ file)
* Run the command to start the server in the main project folder _**quickstart-bootstrap-backend**_<br><br>
`mvn compile quarkus:dev` <br><br>
* If you will use the app component, most probably will need need to activate the push notifications functionality, so you will need to add the _**FCM Server key**_ in the _**NotificationsSender.java**_ file in the folder _**quickstart-bootstrap/quickstart-bootstrap-backend/src/main/java/com/mhmaem/bootstrap/notifications/**_  more details about _**Google Firebase**_ App in the [App Setup](App-Setup) page <br><br>
`public final static String AUTH_KEY_FCM = "Put Your FCM Server key";` <br><br>

# Notes:
* Modifying the files _**docker-compose.yml**_ and _**docker-compose.yml**_ is optional and supposed to be by an expert, so if you are novice it is recommended to keep the default configurations
* If no maven installed on your machine, run the following command instead to start the server<br><br>
`mvn compile quarkus:dev` <br><br>
