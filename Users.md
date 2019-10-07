## Get My User Info

`Get` https://example.com/wp-json/dt/v1/user/my

### Parameters

### Returns
```
[ 
    "ID": 1,
    "user_email": "user@example.com",
    "display_name": "BOB JOE",
    "locale": "fr_FR"
]
```

## Update My User Details

`POST` https://example.com/wp-json/dt/v1/user/update

### Parameters
- **locale** (string) optional. The new user locale

### Returns
`true` on success. WP_ERROR if not
