###Authorize

####Request method:
POST

####Method name:
users/register/{params}


####Params:
login,
password

####Result:
* success: response(200)   
 response body: token  
* wrong login or password: response(400)  
 response body: (empty)  

###Register

####Request method:
PUT

####Method name:
users/register/{params}


####Params:
adminId,
adminToken,
login,
password,
email,
firstName,
secondName,
...

####Result:
* success: response(200)   
 response body: (empty)  
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
adminId - id of admin that creating new user  
adminToken - token of admin  


###Update user

####Request method:
POST

####Method name:
users/update/{params}

####Params:

adminId,
adminToken,
login,
password,
email,
firstName,
secondName,
...

####Result:
* success: response(200)   
 response body: (empty)  
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
adminId - id of admin that updating new user  
adminToken - token of admin  

###Delete user

####Request method:
POST

####Method name:
users/update/{params}

####Params:
adminId,
adminToken,
userId

####Result:
* success: response(200)   
 response body: (empty)  
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
adminId - id of admin that deleting user  
adminToken - token of admin  

###Get user info

####Request method:
POST

####Method name:
users/getInfo/{params}

####Params:
adminId,
adminToken,
userId

####Result:
* success: response(200)   
 response body: json object with user info
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
adminId - id of admin that requesting user info
adminToken - token of admin  

###Get user info

####Request method:
POST

####Method name:
users/getInfo/{params}

####Params:
userId,
userToken

####Result:
* success: response(200)   
 response body: json object with user info
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  


