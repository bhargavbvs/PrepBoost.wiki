# Index

# API Documentation

## Signup

### Endpoint

/users/signup 

### Method

POST

### Fields

| Key  | Description | Type | Required |
| ------------- | ------------- | ----------- | ------------ |
| username  | Username | String | Yes|
| mobile  | Mobile number of the user | String | Yes |
| email | Email of the user | String | No|
| paid  | Is the user a paid/unpaid user i.e. subscribed. While signup default will be 0 | Int | Yes |
| session_id | Session id auto-generated for every user | String | Yes|

### Response code 

Status Codes : 200, 400, 501
Example : 
code : 200 OK

We wanted to take minimal information from the users. However, we wanted to differentiate the users uniquely. So we kept mobile numbers as mandatory for signup. 


## User Details

### Endpoint

/users/{id}

### Method

GET

### OUTPUT

Get the user details in the form of JSON. For example, the JSON format is given below.

```javascript
{
    "ID": 2,
    "Username": "Chaitanya Kumar",
    "Mobile": "+3528906575",
    "Email": "chaintanya@gmail.com",
    "Paid": 0,
    "Session_id": "ajddhyakljhsj",
    "Created_at": "2022-02-04T19:33:20.8491701-05:00",
    "Updated_at": "2022-02-04T19:33:20.8491701-05:00"
}
```

### Response code 

Status Codes : 200, 400, 501
Example : 
code : 200 OK


## Update User Details

### Endpoint

/users/{id}

### Method

POST

### OUTPUT

The user details will be successfully updated and the new user details JSON is given. For example the above user details are modified.

```javascript
{
    "ID": 2,
    "Username": "Chaitanya Kumar Reddy",
    "Mobile": "+3529008785",
    "Email": "chaintanya39@gmail.com",
    "Paid": 0,
    "Session_id": "sfsdfdajddhyakljhsj",
    "Created_at": "2022-02-04T19:33:20.8491701-05:00",
    "Updated_at": "2022-02-04T20:33:20.8491701-05:00"
}
```
### Response code 

Status Codes : 200, 400, 501
Example : 
code : 200 OK

## Delete User Details

### Endpoint

/users/{id}

### Method

DELETE

### OUTPUT

All the user details will be deleted from the database. 

```javascript

{
    "success": true,
    "deleted_id": 4
}
```

### Response code 

Status Codes : 200, 400, 501
Example : 
code : 200 OK