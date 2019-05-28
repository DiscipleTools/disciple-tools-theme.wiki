This page covers endpoints available for all post types like 
* contacts
* groups
* custom post types. Click [[here|Custom post types]] for more information.

### Endpoints

CRU~~D~~
* [[Create post]]: POST /post-type
* [[Get post]]: GET /post-type/id
* [[Update post]]: POST /post-type/id

List
* [[List posts]]: GET /post-type
* [[List posts for typeaheads|list-posts-compact]]: GET /post-type/compact

Comments
* [[Get comment|Post-Comments]]: GET /post-type/id/comments
* [[Create comment|Post-Comments]]: POST/post-type/id/comments
* [[Update comment|Post-Comments]]: POST /post-type/id/comments/id
* [[Delete comment|Post-Comments]]: DELETE /post-type/id/comments/id

Activity
* Get all activity: GET /post-type/id/activity
* Get one activity: GET /post-type/id/activity/id

Shares
* Get shares: GET /post-type/id/shares
* Add shares: POST /post-type/id/shares
* Remove shares: DELETE /post-type/id/shares

