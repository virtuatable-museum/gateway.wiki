# Requests trivias

## Passing parameters

### Passing parameters in a querystring

For GET and DELETE requests on the API, you MUST pass all parameters in the querystring. No parameters will be interpreted from the body for GET and DELETE requests.

### Passing parameters in a JSON formatted body

For POST, PATCH and PUT requests on the API, you MUST pass the parameters as a JSON-formatted body with the request. No querystring parameters will be interpreted for POST, PATCH and PUT requests.