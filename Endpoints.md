
### Endpoints

This section provides an overview of all available API endpoints, organised by functional area. Each page contains the endpoints for a specific feature of the eCommerce API, including request and response details, authentication requirements, validation rules, and example usage where applicable.

Select a section below to view the endpoints for that area of the API.

* [Registration](Endpoints-‐-Registration)



#### /register (POST)

##### Body
<pre>
{  
   "email": "",
   "password": "",
   "confirmPassword": "",
   "firstName": "",
   "lastName": "",
   "phoneNumber": ""
}
</pre>

#### Response

<pre>
{  
   "message": ""
}
</pre>

### /register/verify-email

### /register/request-verify-email

### /2fa/enrol

### /2fa/enrol/confirm

### /2fa/status

### /login

### /login/2fa/verify

### /refresh-token

### /forgotten-password

### /forgotten-password/reset/validate

