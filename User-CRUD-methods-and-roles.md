##Register

###Request method:
PUT

###Method name:
users/register/{params}

###Params:
login,
password,
email,
firstName,
secondName,
...,
adminId,
adminToken

###Result:
success: response(201)   
 response body: (empty)  
failure: response(400)  
 response body (empty)  

###Comment:
adminId - id of admin that creates new user  
adminToken - token of admin  