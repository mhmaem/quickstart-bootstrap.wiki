App component of Quickstart Bootstrap consists of a fluster app (currently targets android platform only), which provide many useful functionalities out of the box

# Setup App
Few steps are required to get the App component up and running:
* Install Flutter framework
* Install Android Studio (recommended) or MS Code IDE
* Modify the App _**package name**_ to match your new project
* Create a new project on _**Google Firebase**_ then create an Android app inside it using the package name you chose in the previous step
* Download the **_google-services.json_** file and place it inside the folder **_quickstart-bootstrap/quickstart-bootstrap-app/android/app/_**
* Update the following configuration in the file **_quickstart-bootstrap/quickstart-bootstrap-app/lib/apis/APIConstants.dart_** to fit the back-end configurations<br><br>
`static const String serverPath = 'http://192.168.1.100:8080';` <br><br>