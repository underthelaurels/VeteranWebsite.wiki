These are all the different endpoints for the /service api.

## /service/add-event (POST)

### Params:

 - **name** _required_: Name of the future community service event posting
 - **date** _required_: Date the event is to take place
 - **time**: Time in 24-hour format (e.g. `13:30`) of when the event takes place
 - **street**: Street address this event takes place at
 - **city**: City of the address
 - **state**: State for the address
 - **zipcode**: zipcode for the address

### Returns

JSON like:

```javascript
{ 
"status":"success" || "failure", 
"message": "success message" || "failure message"
}
```

## /service/get-event (GET)

### Params:

 - **id**: ID of the specific job to get. If `all` not set to true, this must be set
 - **all**: set to either `true` or `false`, must be set if `id` is not set

### Returns:
JSON like:

```javascript
{
    'status':'success',
    (if id set) 'event': event_object
    (if all true) 'events': list_of_events
}
```

## /service/delete-event (POST)

### Params:

 - **id** _required_: ID of the job to delete

## Returns:
JSON like:

```javascript
{
    'status': 'success' || 'failure'
    'message': true || false
}
```





