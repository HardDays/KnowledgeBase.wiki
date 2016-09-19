<details> 
  <summary>Register</summary>
sdsdds
</details>
###Register

####Request method:
PUT

####Method name:
users/register/{params}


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

</details>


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