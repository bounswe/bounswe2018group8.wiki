## Web-Frontend
* Clone the repository to your computer.
* Open a terminal and go to the "frontend" folder in the repository.
* Check if you have "npm" installed and up to date in your computer by following: [npm](https://www.npmjs.com/get-npm)
* Run the comments in this order:
  * `npm install`
  * `npm audit fix`
  * `nohup npm start &`

Your app should be running on http://localhost:3000/ now!
Logs will be added to nohup.out
## Backend
* Clone the repository to your computer.
* Open a terminal and go to the "Project/backend" folder in the repository.
* Check if you have python version 3.6 or higher by running `python3 --version`
* If you don't have it install it from here first: [python](https://www.python.org/downloads/)
* Create a virtual environment by running `pipenv shell`
* Create "config.ini" file and fill it accordingly:

```
[DJANGO]
SECRET_KEY = <your-secret-key>`

[DATABASE]
NAME = <your-database-name>
USER = <your-database-user>
PASSWORD = <your-database-password>
HOST = <your-database-host>
PORT = <your-database-port>
```

* Install the required modules with pip.
* Run `python3 manage.py migrate` for applying the migrations.
* Run `./serve.sh` to run the backend server.

Your backend code should be running on http://localhost:80/ now!

## Android
* Clone the repository to your computer.
* Open Android Studio
* Open android part in Android Studio.
* Build the project.
* Plug in an Android device and run the project.
* The project is running in the device.
* This app needs minimum SDK version of 17 (Jelly Bean)
* This app needs Internet Permission continuously, while this app is active.