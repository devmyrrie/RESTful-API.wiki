Client applications should use the HTTP status code to detect the result of an operation. 

Possible reasons for various HTTP status codes are as follows:


HTTP Status Code  | Cause 
------------------|------
Bad Request (400) | The service is unable to understand and process the request.  
Not Found (404)   | No results were found (on a search request), or object specified in URI does not exist.  
Internal Server Error (500) | The server encountered an unexpected condition which prevented it from fulfilling the request.  