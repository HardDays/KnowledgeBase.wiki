##Image CRUD
Images just saves in memory and allow you to get their path
___
###Add image
####Request method:
POST
####Method name:
images/addImage/{params}
####Params:
token, 
user_id, 
image,
image_name 
####Comment:  
**image** - standard filestream from form 
####Result:  
path to image 
___
###Get image path by id
####Request method:
GET
####Method name:
images/getImagePath/{params}
####Params:
token, 
user_id, 
image_id
___
###Get all images
####Request method:
GET
####Method name:
images/getAllImages/{params}
####Params:
token, 
user_id, 
####Result:
list of (path, id) pairs
