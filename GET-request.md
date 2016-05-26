##  Using POSTMAN 
Let's use the chrome app Postman to make a GET request and show how our API works. More about [POSTMAN](https://github.com/postmanlabs/postman-app-support).
### GET all places  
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
### GET all places in a province  
To get all places in a specific province we must use the following URI  

`/lugares/~{province}`
![GET provinces URI](http://i.imgur.com/6VSGckz.png)  
  
When the Send button is hit, the request is sent and we get the response headers along the requested data:  
###### Response headers:
![Response headers](http://i.imgur.com/X7uwGpi.png)    
###### Response body:
![Requested data](http://i.imgur.com/lS0nOp5.png)
