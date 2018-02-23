# Contact Updating (WIP)
**This page is a work in progress. The code is being made to follow this documentation**

The function source code: [Create contact function](https://github.com/DiscipleTools/disciple-tools-theme/blob/7ae12b653c62e995af71c15c64b65888d8e0f4d2/dt-contacts/contacts.php#L288)

## Parameters 
`function update_contact( int $contact_id, array $fields, $check_permissions = true )`
- contact_id (Required): the id of the contact you want to update
- fields (Required):  an array of fields like name, phone number corresponding to the new contact. More details below.
- check_permissions: check if the signed in user has the permission to perform this action. By default this should be true, unless this is called by an automated process.

## Rest API:
- url: `https://example.com/wp-json/dt/v1/contact/[contact id]`
- type: POST
- data: A JSON string of fields object. **Required** same format as defined below
- contentType: "application/json; charset=UTF-8",
- dataType: "json",

## Returns
- The updated contact
- WP_ERROR, in case something went wrong.

## Fields
Fields have different types. Each type will need it's own syntax.
The list of fields will changed based on your install. For a list of available fields have a look at: [Contact Post Type page](https://github.com/DiscipleTools/disciple-tools-theme/blob/master/dt-contacts/contacts-post-type.php)

### Text
Field examples:
  - title
```  
fields = [
  "title" => "John Doe" 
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
   "overall_status" => "established"
]
```

### Contact Fields
- contact_phone
- contact_email
- contact_address
- contact_facebook
- etc

The are separate from the text fields because there can be more than one of each. A contact can have several phone numbers. Once created each phone number will have it's own meta key.
The example bellow demonstrated how to:
- Create, if you don't include a key, a new field will be created
- Update
- Delete, including the delete flag will remove the number
Phone numbers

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
  "baptism_date" => "2018-12-31" //format Y-m-d
]
```

### Custom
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

Let's say our contact is connected to locations with IDs 1, 3 and 43.
This example will add the location with ID 1 and will remove the location with ID 43. The contact with then be connected to locations 1 and 3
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
  "overall_status" => "established",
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