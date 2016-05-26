##  Using POSTMAN 
Let's use the chrome app Postman to make a GET request and show how our API works. More about [POSTMAN](https://github.com/postmanlabs/postman-app-support).

***

### POST a place  
To POST a place, the URI is `lugares/` as shown below in the red square.The green square indicates the JSON data we want to post. We use localhost instead of an IP because this API  is still under development.  
![Post request](http://i.imgur.com/Q0Nmg4d.png)  
It's important to notice the headers sent along the POST request:  
![POST request headers](http://i.imgur.com/NvE7AlN.png)  
 
If we hit the sent button, a new entry is created.  
The response headers are the following:   
![Response header](http://i.imgur.com/lnrSCpZ.png)   
There we notice the `Location `header which indicates the URL in which the resource is located.  
The status code is 201 Created.
