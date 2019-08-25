## SuperAgent Basics

#### SuperAgent request 
* A request is initiated by using the appropriate method on the request object.
* Then call ```.then()``` to send the request.  Here's an example from the documentation:
```
request
   .get('/search')
   .then(res => {
      // res.body, res.headers, res.status
   })
   .catch(err => {
      // err.message, err.response
   });
```

* You can also pass the method as a string like so:

```
request('GET', '/search').then(success, failure);
```

#### Setting header fields
* Set header fields by invoking ```set()``` with a field name and value

#### Get requests
* The ```.query()``` method accepts objects which will form a query-string.

This
```
 request
   .get('/search')
   .query({ query: 'Manny' })
   .query({ range: '1..5' })
   .query({ order: 'desc' })
   .then(res => {

   });
```
Will create this path ```/search?query=Manny&range=1..5&order=desc.```

### Head requests
* The ```query()``` method can be used for HEAD requests as well.


Sources: https://visionmedia.github.io/superagent/