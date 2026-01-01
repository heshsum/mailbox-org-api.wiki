# Getting started
Before using the API, an APIClient object needs to be initialised, e.g.:  
`api = APIClient.APIClient()`

## Debug mode
The package contains a crude debug mode. This can be activated using the optional `debug_output` parameter of the APIClient object.:  
`api = APIClient(debug_output=True)`

When active, the package will print all calls and responses to stdout, which is helpful when debugging calls or trying to dig through the response details.

## Calling functions
After initialisation, the functions of the package can be used, e.g.:  
`api.hello_world()`

# Authentication
Authentication is done via the auth-function:  
`api.auth(username, password)`

If the authentication was successful, the API will respond with an Auth ID for the session and the authentication level of the account.