###Authorize

####Request method:
POST

####Method name:
users/authorize/{params}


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
admin_id,
admin_token,
login,
password,
email,
first_name,
second_name,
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
admin_id - id of admin that creating new user  
admin_token - token of admin  


###Update user

####Request method:
POST

####Method name:
users/update/{params}

####Params:

admin_id,
admin_token,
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
admin_id - id of admin that updating new user  
admin_token - token of admin  

###Delete user

####Request method:
POST

####Method name:
users/update/{params}

####Params:
admin_id,
admin_token,
user_id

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
admin_id - id of admin that deleting user  
admin_token - token of admin  

###Get user info

####Request method:
POST

####Method name:
users/getInfo/{params}

####Params:
admin_id,
admin_token,
user_id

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
admin_id - id of admin that requesting user info  
admin_token - token of admin  

###Get user info

####Request method:
POST

####Method name:
users/getInfo/{params}

####Params:
user_id,
userToken

####Result:
* success: response(200)   
 response body: json object with user info  
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  


