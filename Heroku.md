### To get started with get you will need to set up:
* Git
* Node
* npm

### To create an app with heroku, in the terminal you will:
* Clone a repository using git
* cd into your folder
* type ```$ heroku create```
* Deploy your code by typing ```$ git push heroku master```
* Ensure once instance of app is running by typing heroku ```$ ps:scale web=1```
* to visit the app type ```$ heroku open```


### View Logs
* To view logs with information about your app input ```$ heroku logs --tail```
* Press ```Control C``` to quit out of the logs

### Define a Procfile
* A procfile is a text file in the root directory of your application that declares what command should be executed to open your app

Source: https://devcenter.heroku.com/articles/getting-started-with-nodejs