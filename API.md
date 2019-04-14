This is a summary of the different endpoints for the VeteranConnect site.
Current public IP address: 35.245.223.73

# APIs:

***

## /user/register

### Params:

 - **username**: obvious

 - **password**: also obvious, but not hashed yet, that's coming soon

 - **first_name**: *optional* first name of the user

 - **last_name**: *optional* last name of the user

 - **email**: *optional* email of the user

### Returns:
JSON of format:

`{`

    `"status": "success" || "failure",`

    `"message": "string describing what happened",`

    `"username": "string username of user if register was successful",`

    `"reason":"error string if there was a problem"`

`}`

***

## /user/login

### Params:

 - **username**: obvious

 - **password**: also obvious

### Returns:
JSON of format

`{`

    `"status": "success" || "failure",`

    `"message": "string describing what happened",`

    `"user_id": "string id of user if login was successful",`

    `"reason":"error string if there was a problem"`

`}`

***

## /user/logout
**NOTE: This API will change because of the security vulnerability of logging someone else out**
### Params:

 - **username**: obvious

### Returns:
Nothing yet, don't really know what we plan to do here, but this should work for the site since the `session` variable is what is modified in flask
