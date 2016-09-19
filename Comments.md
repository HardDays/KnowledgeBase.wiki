###Add comment

####Request method:
PUT

####Method name:
comments/add/{params}

####Params:
user_id,
user_token,
article_id,
comment,
text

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
comment - user comment  
text - text with error in article

###Get comments

####Request method:
POST

####Method name:
comments/get_list/{params}

####Params:
user_id,
user_token,

####Result:
* success: response(200)   
 response body: json object with list of comments
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  

###Delete 

####Request method:
PUT

####Method name:
comments/delete/{params}

####Params:
user_id,
user_token,
comment_id

####Result:
* success: response(200)   
 response body: (empty)
* failure: response(400)  
 response body: (empty)  
* wrong token or expired: response(401)  
 response body: (empty)  
* no permissions: response(403)  
 response body: (empty)  




