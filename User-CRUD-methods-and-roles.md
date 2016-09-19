###Register

####Request method:
PUT

####Method name:
users/register/{params}

<details> 
  <summary>Q1: What is the best Language in the World? </summary>
   A1: JavaScript 
</details>

####Params:
login,
password,
email,
firstName,
secondName,
...,
adminId,
adminToken

####Result:
success: response(201)   
 response body: (empty)  
failure: response(400)  
 response body (empty)  

####Comments:
adminId - id of admin that creating new user  
adminToken - token of admin  

###Update user

####Request method:
PUT

####Method name:
users/update/{params}

####Params:
login,
password,
email,
firstName,
secondName,
...,
adminId,
adminToken

####Result:
success: response(201)   
 response body: (empty)  
failure: response(400)  
 response body (empty)  

####Comments:
adminId - id of admin that updating new user  
adminToken - token of admin  