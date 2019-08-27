### To get started with Heroku you will need to set up:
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


### Declare App Dependencies
* To create an app type ```$npm init --yes```
* Then do an ```$ npm install``` to install the appropriate node version with its dependencies.

### Run the App Locally
* ```$ heroku local web``` to run your app locally.  This will examine the Procfile and determine what to run.  Exit using ```$ Ctrl C```

### Push Local Changes
* First, you'll want to add some changes using ```$ npm install <what you're installing>```
* Test it locally with ```$ npm install``` and ```$heroku local```
* Next, do an ACP like you normal would, make sure to push like so ```$ git push heroku master```


#### Notes from Lena
```
In 'resources' tab
In the 'add on'
Search: heroku postgress
Click on the free version
Go to the 'settings' tab
Click on 'reveal config vars'
Your postgres url should be there
Add your API variables and keys from your .env
In your terminal: heroku pg:psql -f schema.sql -a HEROKU_APP_NAME
```

Source: https://devcenter.heroku.com/articles/getting-started-with-nodejs