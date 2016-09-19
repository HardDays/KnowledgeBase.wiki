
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
success: response(201)   
 response body: (empty)  
failure: response(400)  
 response body (empty)  
no permissions: response(403)  
 response body (emppty)  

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
success: response(200)   
 response body: (empty)  
failure: response(400)  
 response body (empty)  
no permissions: response(403)  
 response body (emppty)  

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
* response body: (empty)  
* failure: response(400)  
* response body (empty)  
* no permissions: response(403)  
* response body (emppty)  

####Comments:
adminId - id of admin that deleting user  
adminToken - token of admin  

