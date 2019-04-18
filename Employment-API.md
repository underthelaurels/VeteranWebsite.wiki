These are all the different endpoints for the /employment api.

## /employment/add-job

### Params:

 - **title** _required_: Title of the future job posting

 - **description** _required_: A full job description as a string

 - **industry**: the particular industry the job focuses in as a string (e.g. "Finance", "Block Chain")

 - **due_date**: If this job has a date the application is due by, add it here in format "YYYY-MM-DD"

### Returns

JSON like:

```javascript
{ 
"status":"success" || "failure", 
"id":id_of_job_in_db (only is status was success), 
"message": "failure message" (only if status was failure)
}
```

## /employment/get-job

### Params:

 - **id** _required_: job_id of the job in question

### Returns

JSON like:

```javascript
{ 
"status": "success", 
"job": job as a JSON object
}
```

## /employment/delete-job

### Params:

 - **id** _required_: job_id of the job in question

### Returns

JSON like:

```javascript
{ 
"status": "success", 
"message": true || false, depending if actually deleted
}
```


# Coming APIs:

 - /employment/make-employee
 - /employment/make-employer

These will be used to turn a generic user into either an employee or employer
