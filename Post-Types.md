This page covers endpoints available for all post types like 
* contacts
* groups
* custom post types. Click [[here|Custom post types]] for more information.

### Endpoints

CRUD
* [Create post](#create-post): POST /post-type
* [Get post](#get-post): GET /post-type/id
* [Update post](#update-post): POST /post-type/id

List
* [List posts](#list-posts): GET /post-type
* [List posts for typeaheads](#list-posts-compact): GET /post-type/compact

Comments
* Get comment: GET /post-type/id/comments
* Create comment: POST/post-type/id/comments
* Update comment: POST /post-type/id/comments/id
* Delete comment: DELETE /post-type/id/comments/id

Activity
* Get all activity: GET /post-type/id/activity
* Get one activity: GET /post-type/id/activity/id

Shares
* Get shares: GET /post-type/id/shares
* Add shares: POST /post-type/id/shares
* Remove shares: DELETE /post-type/id/shares


***

# Create Post
`POST` https://example.com/wp-json/dt/v2/{post_type}/

Requires permission: `create_{post_type}`

### Parameters:
Body params: See [Fields Format](#fields-format)

Query params: add `?silent=true` to disable notifications


### Returns
See [Get Post](#get-post)

***

# Get Post
`GET` https://example.com/wp-json/dt/v2/{post_type}/{post_id}/

Requires permission: `access_{post_type}`

## Returns
(json object): the contact. Each field type will show in a different way:
- **"ID"**
- **"title"**:"Jonh Doe",
- **"created_date"**:"2018-06-05 16:07:16",
- **"last_modified"**:"1552987784",  //date the contact has last been modifield
- **text fields**

```
"field_key": "text"
```
- **multi_select fields**
```
"field_key": [ 
    "option_key", 
    "option_key",
    ... 
]
```
- **key_select fields**
```
"field_key": {
   "key":"option_key",
   "label":"option_label"
},
```
- **connection fields**
```
"field_key": [ 
   { 
       "ID":{post_id},
       "post_type":"{post_type}",
       "post_date_gmt":"2018-05-29 13:12:01",
       "post_date":"2018-05-29 13:12:01",
       "post_title":"{post_title}"
   },
   ...
]
```
- **date fields**
```
"field_key": {
    timestamp: "1552953600",  //unix timestamp and the date
    formatted: "March 19, 2019" // date formatted base on selected date format in WP settings
}
```


***

# Update Post
`Post` https://example.com/wp-json/dt/v2/{post_type}/{post_id}/

Requires permission: `update_any_{post_type}` or the record to be shared with the user.

### Parameters 
Body params: See [Fields Format](#fields-format)

Query params: add `?silent=true` to disable notifications

### Returns
See [Get Post](#get-post)

***

# List Posts


***

# Fields Format

Fields have different types. Each type will need it's own syntax.
The list of fields will changed based on your install. For a list of available fields have a look at: [Contact Post Type page](https://github.com/DiscipleTools/disciple-tools-theme/blob/master/dt-contacts/contacts-post-type.php)

**Text**

Field examples:
  - title
```  
fields = [
  "title" => "John Doe" 
]
```

### boolean
Field examples:
  - update_required
  - accepted


```
fields = [
   "update_required" => true
]
```

### key_select
Field examples:
  - overall_status
  - seeker_path

The options for each of these can be found in the [Contact Post Type page](https://github.com/DiscipleTools/disciple-tools-theme/blob/master/dt-contacts/contacts-post-type.php)
The key is used to set save the field instead of the value.
```
fields = [
   "overall_status" => "active"
]
```

### multi_select
Field examples:
  - sources
  - tags
  - milestones
 
```
$fields = [
  "sources" => [
    "values" => [ 
      [ "value" => "web" ],  //add new, or make sure it exists
      [ "value" => "phone", "delete" => true ] //remove existing
    ],
    "force_values" => false // true will set source to the values entries. removing all others
  ]
]
```

### Contact Fields
- contact_phone
- contact_email
- contact_address
- contact_facebook
- etc

There are three actions you can take:
- Create, if you don't include a key, a new field will be created
- Update, include the key and value to update
- Delete, including the key and the delete flag will remove the Phone number

```
$fields = [
  "contact_phone" => [
    ["value" => "94 39 29 39"], //create
    ["key" => "contact_phone_123", "value" => "43 42 45 43"],  //update
    ["key" => "contact_phone_123", "delete" => true] //delete
  ] 
]
```
To change a detail on a contact method:
```
$fields = [
  "contact_phone" => [
    ["key" => "contact_phone_123", "verified" => true],  //update verified flag
  ]
]
```

### Date
- baptism_date
```
$fields = [
  "baptism_date" => "2018-12-31" //format yyyy-mm-dd
]
```

### user_select
- assigned_to //int, a user id

```
$fields = [
   "assigned_to" => 4  //the id of the user
]
```

### Number
- quick_button_no_answer
- quick_button_phone_off
- quick_button_phone_off
- quick_button_contact_established
- quick_button_meeting_scheduled
- quick_button_meeting_complete
- quick_button_no_show
```
$fields = [
  "quick_button_no_answer" => 3
]
```

### Connections
- locations
- groups
- people_groups
- baptized_by
- baptized 
- coaching 
- coached_by
- subassigned
- relation

Let's say our contact is connected to locations with IDs 1, 3 and 43.
This example will add the location with ID 1 and will remove the location with ID 43. The contact will then be connected to locations 1 and 3
```
$fields = [
  "locations" => [
    "values" => [ 
      [ "value" => 1 ],
      [ "value" => 43, "delete" => true ]
    ],
    "force_values" => false // true will set locations to the values entries. removing all others
  ]
]
```
This example will remove locations 1 and 3 and leave the contact connected to location 5:
```
$fields = [
  "locations" => [
    "values" => [ 
      [ "value" => 5 ],
    ],
    "force_values" => true // true will set locations to the values entries. removing all others
  ]
]
```



## Fields example together
```
$fields = [
  "title" => "Bob",
  "overall_status" => "active",
  "contact_phone" => [
    ["value" => "43 42 45 43"],
    ["value" => "94 39 29 39"]
  ],
  "locations" => [ 
    "values" => [
      [ "value" => "9" ]
    ]
  ],
  "quick_button_no_answer" => 3,
  "baptism_date" => "2017-11-34",
]
Disciple_Tools_Contacts::create_contact( $fields, true )

```
## JavaScript example with REST
```
jQuery.ajax({
  type: "POST",
  data: JSON.stringify({
    title:"bob", 
    contact_phone:[{value:"12324"}]
  }),
  contentType: "application/json; charset=utf-8",
  dataType: "json",
  url: wpApiSettings.root + `dt/v1/contact/create`,
  beforeSend: function(xhr) {
    xhr.setRequestHeader('X-WP-Nonce', wpApiSettings.nonce);
  }                
```