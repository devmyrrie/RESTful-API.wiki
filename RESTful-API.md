
## RESTful URI format
Each resource in the database has a unique locator URI, in the following format:  
  
`http://ceip.ucr.ac.cr/{lugares}/{provincia}/{numero}`

![RESTful URIs](http://i.imgur.com/CGU0eoc.png)
  
 To distinguish  a "provincia" from a "lugar" we must add at the beggining  of the "provincia" this character: **~**.  
For example: `/~San-Jose/Amys-Coffe`

If something goes wrong, or any parameter is missing, a 400 Bad Request HTTP error code is returned.  

## Supported methods
* [POST](https://github.com/devmyrrie/RESTful-API/wiki/Request-Examples): create
* [GET](https://github.com/devmyrrie/RESTful-API/wiki/Request-Examples):  obtain

## Content negotiation
All services support the standard HTTP/1.1 content negotiation method.
The client must  specify at least the  following headers:
* The JSON response format using the `Accept: application/json` header in the HTTP request. 
* The JSON format in which the data is being sent, using the `Content-Type: application/json` header.  
  
## Server headers
* `Content-type: application/json`, to specify  that the data is in JSON format.
* `Location: URL`, if a `POST` was requested.