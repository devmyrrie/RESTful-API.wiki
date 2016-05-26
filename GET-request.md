# Request Examples
Let's use the chrome app Postman to make a POST and a GET request and show how our API works.
### GET
* #####  All Places  
      To get all places, the URI is `lugares/` as shown below in the red square. We use `localhost `instead of the IP since this API is still under development.
      ![GET request](http://i.imgur.com/FZ8UpF0.png)
  
      It is important to notice the headers being sent with the request:
      * Content-type: application/json
      * Accept: application/json  
        
    When  the Send button is hit, the request is sent and we get the response headers along the requested data:  
    ###### Response headers:
    ![Response headers](http://i.imgur.com/X7uwGpi.png)  
    ###### Response body:
    ![Requested data](http://i.imgur.com/QMNyYda.png)
