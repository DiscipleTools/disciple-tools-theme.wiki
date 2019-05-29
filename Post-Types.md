This page covers endpoints available for all post types like 
* contacts
* groups
* custom post types. Click [[here|Custom post types]] for more information.

### Endpoints

CRU~~D~~
* [[Create post]]: POST dt-posts/v2/post-type
* [[Get post]]: GET dt-posts/v2/post-type/id
* [[Update post]]: POST dt-posts/v2/post-type/id

List
* [[List posts]]: GET dt-posts/v2/post-type
* [[List posts for typeaheads|list-posts-compact]]: GET dt-posts/v2/post-type/compact

Comments
* [[Get comment|Post-Comments]]: GET dt-posts/v2/post-type/id/comments
* [[Create comment|Post-Comments]]: POST dt-posts/v2/post-type/id/comments
* [[Update comment|Post-Comments]]: POST dt-posts/v2/post-type/id/comments/id
* [[Delete comment|Post-Comments]]: DELETE dt-posts/v2/post-type/id/comments/id

Activity
* Get all activity: GET dt-posts/v2/post-type/id/activity
* Get one activity: GET dt-posts/v2/post-type/id/activity/id

Shares
* Get shares: GET dt-posts/v2/post-type/id/shares
* Add shares: POST dt-posts/v2/post-type/id/shares
* Remove shares: DELETE dt-posts/v2/post-type/id/shares

Following
* Get users following: GET dt-posts/v2/post-type/id/following

Settings
* Get settings: GET dt-posts/v2/post-type/id/settings
* Multi_select values: GET dt-posts/v2/post-type/id/multi-select-values