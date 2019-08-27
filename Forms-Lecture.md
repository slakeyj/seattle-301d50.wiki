#### Forms
* Forms are built to take you to another page with the new information.  We circumvented this in 201 using .preventDefault();
* .get(): a url request: information on the envelope
* .post(): another url request that comes with packets of information that are stored inside of it:  information inside of the envelope
* in html ```<form action="/contact" method="post">```

```
 'use strict';

const express = require('express');

const app = express();

// Middleware - functions that run in the middle of your code running
// app.use tells express to use the function passed in in the middle of routes
// sets us up with a place to store publicly served files (in this case, a directory called public)
// express.static directs you to the public folder, by default if there is an index, it gives you the index
// additionally, it makes other files like images, css, frontend javascript available
app.use(express.static('./public'));

// will write into every express app, don't worry about details for now
//this line of code takes all the form data and stores it in the request.body
app.use(express.urlencoded({ extended: true }));

// app.get becomes app.post
app.post('/contact'), (req, res) => {
  console.log(req.body);
  // to check it's working on front end
  // res.send('it worked for me too');
  //can send a file back, as long as it is in the public folder specified in express.static, need to also declare root folder
  // this will render to localhost:3000/contact
  res.sendFile('./thanks.html', { root: './public' });
}

// add || if you don't have .env
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => { console.log(`app is up on PORT ${PORT}`) });

```


#### EJS
* EJS is a server side templating library
* ```npm install ejs```
* ```<%= %>```  : Evaluates the javascript and prints the value onto the page 