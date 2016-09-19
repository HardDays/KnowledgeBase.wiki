###Get section roles

####Request method:
PUT

####Method name:
roles/get_section_roles/{params}

####Params:
admin_id,
admin_token

####Result:
* success: response(200)   
 response body: list of json objects with section roles
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

###Get global roles

####Request method:
PUT

####Method name:
roles/get_global_roles/{params}

####Params:
admin_id,
admin_token

####Result:
* success: response(200)   
 response body: list of json objects with global roles
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  
