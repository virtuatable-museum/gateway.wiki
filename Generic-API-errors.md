# Generic API errors

Some errors are the same throughout the whole API, instead of listing them in all the README files on each service, you can find them all here.

## Bad Request (400) errors

### Inactive route error

__Status :__ 400 (Bad Request)  
__Body :__ `{'message' : 'inactive_route'}`  
__Meaning :__ The route you're trying to reach has been marked inactive and therefore no request can be issued on it.  
__Solution :__ Contact us for further informations on why this route has been marked inactive.  

### Inactive service error

__Status :__ 400 (Bad Request)  
__Body :__ `{'message' : 'inactive_service'}`  
__Meaning :__ The service you're trying to reach has currently been updated as inactive, and can't be reached.  
__Solution :__ Contact us for further reasons on why the service has been marked inactive.

### No application key error

__Status :__ 400 (Bad Request)  
__Body :__ `{'message' : 'bad_request'}`  
__Meaning :__ You've not provided an application key in the `app_key` field in the querystring or the request body.  
__Solution :__ Provide a valid application key in the `app_key` field.

### No gateway token error

__Status :__ 400 (Bad Request)  
__Body :__ `{'message' : 'bad_request'}`  
__Meaning :__ You've not provided a gateway token in the `token` field in the querystring or the request body.  
__Solution :__ Provide a valid application key in the `token` field.

### No instance available error

__Status :__ 400 (Bad Request)  
__Body :__ `{'message' : 'no_instance_available'}`  
__Meaning :__ The several instances of the service have all been marked as inactive, therefore none can be reached.  
__Solution :__ Contact us for further informations on why all instances are currently available.

## Not Found (404) errors

### Application not found error

__Status :__ 404 (Not Found)  
__Body :__ `{'message' : 'application_not_found'}`  
__Meaning :__ You have provided an `app_key` field with a value that does not correspond to any unique identifier for an application in the database.  
__Solution :__ Check your application existence, and the spelling of your application key.

### Gateway not found error

__Status :__ 404  
__Body :__ `{'message' : 'gateway_not_found'}`  
__Meaning :__ The gateway has given a value in the `token` field that does not correspond to any gateway in the database.  
__Solution :__ You can't do anything about it yourself, contact us for further informations about infrastructure status.