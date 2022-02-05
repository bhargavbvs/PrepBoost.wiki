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

We wanted to take minimal information from the users. However, we wanted to differentiate the users uniquely. So we kept mobile numbers as mandatory for signup. 




