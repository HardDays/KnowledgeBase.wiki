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

####Comments:
Возвращает список типов ролей для секции (админ, юзер и тд). Использовать эту, в случае когда суперюзер выбирает роль пользователя для раздела.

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

####Comments:
Возвращает список типов глобальных ролей (суперюзер тд). Использовать в будущем, сейчас не надо