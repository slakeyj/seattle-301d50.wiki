* When cloning someone else's server repository, put in ```$ npm install``` to download all app dependencies that exist in the .env
* Postman is useful for traversing through API data.  Can console.log(urlToVisit), copy url from terminal, and paste into postman.

Client/Server Model:
* **Client**/Front End/City Explorer: type in URL and make a **Request(http)** with jQuery($.get)
* Lands on **Server** and is handled by **Express** and lands at app.get('/events')
* Server becomes a client and makes a **Request** from **SuperAgent**.  **Responds** with Eventbrite API
* Sends response back to client/front end

