# Contact Creation

In code [Create contact funtion](https://github.com/DiscipleTools/disciple-tools-theme/blob/7ae12b653c62e995af71c15c64b65888d8e0f4d2/dt-contacts/contacts.php#L114)

## Parameters 
`create_contact( array $fields = [], $check_permissions = true )`
- fields: an array of fields like name, phone number corresponding to the new contact. More details below.
- check_permissions: check if the signed in user has the permission to perform this action. By default this should be true, unless this is called by an automated process.

## Rest API:
- url: `https://example.com/wp-json/dt/v1/contact/create`
- type: POST
- data: A JSON string of fields
- contentType: "application/json; charset=UTF-8",
- dataType: "json",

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
   overall_status => "established"
]
```

### Contact Fields
- Phone
- Email
- Address

In the create function this is the same as the 

```


```


## Fields example
```
$fields = [

]
```
