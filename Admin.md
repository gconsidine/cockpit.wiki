**Admin** is one of several services of **cockpit** that reach out to a web-based API.  In order for this area to work as expected, a contract needs to be fulfilled.  The methods listed below call out to a web-based API using HTTP methods and URIs that can be specified in the configuration.  Each call sends data formatted as specified below and expects a particular JSON structure in response.

To read about how to change the paths of your API calls, visit [here](Configuration).

### API documentation

* [Admin.getUser](#admingetuser)
* [Admin.createUser](#admincreateuser)
* [Admin.editUser](#adminedituser)
* [Admin.removeUser](#adminremoveuser)
* Admin.getPendingActivation
* Admin.activate
* Admin.getPendingReset
* Admin.resetRequest
* Admin.resendActivation
* Admin.login


--

#### Admin.getUser()

`Admin.getUser(request, callback)`

Overview...

**request** `<object>`

```
request = {user: {}}; // Fetches all users

request = { // Can request a subset of users by including user fields and values
  user: {
    email: 'some
  }
};
```

**callback** `<function>`

```
function(error, request, response) {
  // Implementation   
}
```

**error** `<boolean>`: Indicating success or failure of the call itself

**request** `<object>`: The original request object passed as the first argument in `Admin.getUser()`

**response** `<object>`:

```
{
  ok: <boolean>, // Indicating success or failure of the operation
  message: <string>, // Formatted string description of the operation to display
  data: [ // Array of user objects (length >= 0 on success) or null on failure
    { 
      name: <string>,
      email: <string>,
      role: <string>,
      id: <string>,
      status: <string>,
      createdAt: <number>
      
      // Additional fields optional in return, but won't be used.
    }
  ]
}
```
--