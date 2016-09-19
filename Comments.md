###Get user list

####Request method:
POST

####Method name:
comments/add/{params}

####Params:
user_id,
user_token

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
admin_id - id of admin that requesting user list
admin_token - token of admin  
