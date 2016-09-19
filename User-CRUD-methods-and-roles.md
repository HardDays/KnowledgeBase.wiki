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
users/get_info/{params}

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
users/get_info/{params}

####Params:
user_id,
user_token

####Result:
* success: response(200)   
 response body: json object with user info  
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  

###Assign global role

####Request method:
POST

####Method name:
users/assign_global_role/{params}

####Params:
admin_id,
admin_token,
user_id,
role_id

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
admin_id - id of admin that creating user role  
admin_token - token of admin  

###Assign section role

####Request method:
POST

####Method name:
users/assign_section_role/{params}

####Params:
admin_id,
admin_token,
user_id,
section_id,
role_id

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
admin_id - id of admin that creating user role  
admin_token - token of admin  

###Get global permissions

####Request method:
POST

####Method name:
users/get_global_permissions/{params}

####Params:
admin_id,
admin_token,
user_id

####Result:
* success: response(200)   
 response body: json object with list of global permissions
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
admin_id - id of admin that creating global role 
admin_token - token of admin  

###Get global permissions

####Request method:
POST

####Method name:
users/get_global_permissions/{params}

####Params:
user_id,
user_token

####Result:
* success: response(200)   
 response body: json object with list of global permissions
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  

###Get section permissions

####Request method:
POST

####Method name:
users/get_section_permissions/{params}

####Params:
admin_id,
admin_token,
user_id,
section_id

####Result:
* success: response(200)   
 response body: json object with list of section permissions
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
admin_id - id of admin that requesting creating roles  
admin_token - token of admin  

###Get sectiom permissions

####Request method:
POST

####Method name:
users/get_section_permissions/{params}

####Params:
user_id,
user_token,
section_id

####Result:
* success: response(200)   
 response body: json object with list of section permissions
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  

###Get user list

####Request method:
POST

####Method name:
users/get_list/{params}

####Params:
admin_id,
admin_token

####Result:
* success: response(200)   
 response body: json object with list of users
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
admin_id - id of admin that requesting user list
admin_token - token of admin  

###Find user

####Request method:
POST

####Method name:
users/find/{params}

####Params:
admin_id,
admin_token,
user_login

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
admin_id - id of admin that finding user  
admin_token - token of admin  

###Get user list

####Request method:
POST

####Method name:
users/get_list/{params}

####Params:
admin_id,
admin_token

####Result:
* success: response(200)   
 response body: json object with list of users
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

####Comments:
admin_id - id of admin that requesting user list
admin_token - token of admin  

###Get section users

####Request method:
POST

####Method name:
users/get_section_users/{params}

####Params:
admin_id,
admin_token,
section_id

####Result:
* success: response(200)   
 response body: json object with user list and roles
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

