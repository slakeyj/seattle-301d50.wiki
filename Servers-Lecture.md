* package.json - keeps track of dependencies (libraries)
* npm = node package manager
* node is a run time environment
* ```$ npm install``` - looks for package.json and installs its dependencies
* ``` $npm start ``` - start a server on the back end;
* Typing ```$ node ``` will open run time environment

#### Ports
* ports are like a telephone switchboard
* when you connect to a port it will give you the server that lives there
* you can have multiple ports
* .env stores secrets (API keys)
* ```process.env.PORT``` - goes into .env, finds PORT value, processes that value
* ```$ npm i dotenv``` installs dotenv
* ```require('dotenv').config();``` must require to use
* need to tell server to serve public files
* You typically have to restart the server with every change to see it. But using the command ```$ nodemon``` fixes that issue.  It's like live-server for the back end.

#### Heroku 
* Hosts Servers
* Follow these steps to set up with Heroku:
  * ```$ git remote -v``` shows current origin
  * ```$ heroku create app-name```
  * ```$ git remote -v``` connects to heroku
  * ```$ git push heroku master
  * Save express into package lock ```$ npm i -s express dotenv```
  * On Heroku site connect to github and enable auto deploys

