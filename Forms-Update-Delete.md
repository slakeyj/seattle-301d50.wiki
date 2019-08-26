### Sending Form Data

#### Where does the data go when a form is submitted?
* A client (web browser) sends a request to a server using HTTP protocol.
* The server answers the request via the same protocol.
* The form is just a user-friendly way of configuring the request and sending data to the server.

#### Form attributes:
* **action**: defines where data is sent when the form is submitted. It must be a valid URL.
* **method**: defines how data is sent. The most common are GET and POST.
  * The **GET** method: the browsers asks the server to send back a given resource. In this case, the browser sends back an empty body.
    * If a form is sent via this method, the data sent to the server is appended to the URL.
  * The **POST** method: If a form is sent using this method, the data is appended to the body of the HTTP request. No data will be appended to the URL.
Sources:
https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data