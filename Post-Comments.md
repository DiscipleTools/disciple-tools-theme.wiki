## Get comments

`Get` https://example.com/wp-json/dt-posts/v2/{post_type}/{post_id}/comments

### Parameters
- **number** (int) optional. How many comments to return
- **offset** (int) optional. How many comments to skip (for pagination)

### Returns
(array) An array of comments. For comment format see https://codex.wordpress.org/Function_Reference/get_comment


## Create a comment

`POST` https://example.com/wp-json/dt/v2/{post_type}/{post_id}/comments

### Parameters
- **comment** (string) the body of the comment. 
- **date** (string) optional. format "Y-m-d H:i:s"

Query params: add `?silent=true` to disable notifications

### Returns
(object) The default wordpress comment. See https://codex.wordpress.org/Function_Reference/get_comment

## Update a comment

`POST` https://example.com/wp-json/dt/v2/{post_type}/{post_id}/comments/{comment_id}

### Parameters
- **comment** (string) the body of the comment. 

### Returns
(object) The default wordpress comment. See https://codex.wordpress.org/Function_Reference/get_comment

## Delete a comment

`DELETE` https://example.com/wp-json/dt/v2/{post_type}/{post_id}/comments/{comment_id}


### Returns
(bool) true if the contact was deleted