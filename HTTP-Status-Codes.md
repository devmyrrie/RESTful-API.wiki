Client applications should use the HTTP status code to detect the result of an operation. 

ProhDis RESTful API  uses at least the following HTTP status codes:


HTTP Status Code  | Cause 
------------------|------
Bad Request (400) | The service is unable to understand and process the request.  
Not Found (404)   | No results were found (on a search request), or object specified in URI does not exist.  
Internal Server Error (500) | The server encountered an unexpected condition which prevented it from fulfilling the request.  
Created (201) | The request has been fulfilled and resulted in a new resource being created. .  
Accepted (202) | The request has been accepted for processing.
Ok (200) | The request has succeeded.