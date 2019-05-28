## Create a comment

`POST` https://example.com/wp-json/dt/v2/{post_type}/{post_id}/comments

**Parameters**
- **comment** (string) the body of the comment. 
- **date** (string) optional. format "Y-m-d H:i:s"

Query params: add `?silent=true` to disable notifications

**Returns**
(array). The default wordpress comment. See https://codex.wordpress.org/Function_Reference/get_comment

