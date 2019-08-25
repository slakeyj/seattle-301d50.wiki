(This is an outline of the videos on EJS)

#### Getting Started with EJS
* In your terminal:
  * ```npm init -y```
  * ```npm install --save express body-parser cors ejs```
* In your js file:
``` 
const express = require('express');
const bodyParser = require ('body-parser);
const cores = require('cors');
const path = require('path');

const app = express();
app.use(bodyParser());
app.use(cors());
app.set('views', path.join(__dirname, 'views'));
```
* The last line explained:
  * For the views of ejs, concatenate the current working directory in a folder called 'views'

* Create a file called index.ejs

```
app.set('view engine', 'ejs');
app.get('/', function(request, response) {
  response.render('index');
});
app.listen(8000, function() {
console.log('heard on 8000');
});

```
#### Injecting Values into the Views
* response.render can take 3 parameters: string of filename which is view, an object of local variables, and a callback
```
response.render('index',  {
  foo: 'bar'
});

```

This makes foo available in our index.ejs file.  So in your index.ejs file you can do the following:
```
<h1>Hello <% foo %></h1>
```
* It will output Hello Bar when your page is rendered.

#### For Loops and Arrays
* You can use ejs to loop through data and output it to your rendered page. For example, you put an object with a list of multiple properties in your response.render.
* In index.ejs:
```
<ul>
  <% for(var person of people) { %>
  <li> <%= person.name %></li>
  <% } %>
</ul>
```

#### If/Else Statements
* Works similarly to a for loop:
```
<ul>
  <% if(person.name === 'dave' { %>
  <li> This is definitely<%= person.name %>!</li>
  <% } else {%>
  <li> This is definitely not dave! This is <%= person.name %>! 
  </li>
 <% }%>
</ul>
```

#### Layouts
* Not native to express. Must be added with ```npm install -save express-ejs-layouts```
* In server.js add in the appropriate place:
 ```
var expressLayouts = require('express-ejs-layouts');
app.use(expressLayouts);
```
* Create a layout.ejs file
* You can create your typical html file layout and then add in things like:
```
<% body %>
```
#### Partials
* Native to ejs
* Useful for navbar, footer, anything reusable that stays static
* In layout.ejs below <% body %>
```
<% include('partials/onepartial') %>
```
* This will include a file called onepartial residing in the partials directory into layout.ejs



Source: https://www.youtube.com/watch?v=63IurQvsw9w&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt&index=2

