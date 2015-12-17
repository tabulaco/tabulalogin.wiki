Welcome to the tabulalogin wiki!

This library manage the authentication of Tabula project using JWT. To use it, download it inside `node-modules` and install dependencies using `npm install`

All the protected pages will be served under `/api`. Authentication is made over `/api/authenticate`
# Usage
```
var express = require('express');
var app = express();

var apiRoutes = require('tabulalogin')();
apiRoutes.app = app; 
apiRoutes.express = express;
apiRoutes.tokenkey = 'mysecret';  // Secret word to validate tokens
// Function to validate user. body is an object with name and password attributes
apiRoutes.authenticator = function(body, callback){
// Code to validate user based on body
	var auth = true;
	callback(auth);
};
apiRoutes.expiration = 3600; //Expiration of token in seconds
apiRoutes.setup();
//All routes that are being protected, must be defined inside .routes
apiRoutes.routes.get("/", function(req, res){
	res.json({message : "Welcome!!!"});
});
```

