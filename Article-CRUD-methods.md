##Article CRUD
Articles are tree-like structured. Any article can be section. If you delete article that has children all subtree will be deleted. (example: if you delete section, all articles from this section will be deleted too).

###Add article
####Request method:
PUT
####Method name:
articles/addArticle/{params}
####Params:
token,
title
body, 
author_id, 
parent_article_id,
archivation_time,
is_section. 
####Comment:  
**parent_article_id** - id of previous article in tree structure  
**archivation_time**  - timestamp, when article should be moved to archive  
**is_section**        - is this article section or not  

###Delete article
####Request method:
DELETE
####Method name:
articles/deleteArticle/{params}
####Params:
article_id

###Update Article
####Request method:
PUT
####Method name:
articles/updateArticle/{params}  
####Params:  
*The same as in*
**addArticle**

###Get Article
###UpdateArticle
####Request method:
PUT
####Method name:
articles/getArticle/{params}
####Params:  
article_id  
####Result:
title,
body, 
author_id, 
parent_article_id,