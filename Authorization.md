## POST /api/v1/sign_in/ - User authorization

Sign in user and create (or get) a Token object

### Request parameters

* `email` - type: `string` - user's email
* `password` - type: `string` - user's password

### Errors - status `400`

* email - `This field is required`
* password - `This field is required`

### Response parameters

* `token` - encrypted authorization token


### Request examples

```json
POST /api/v1/sign_in/ HTTP/1.1
Host: 0.0.0.0:8080
Content-Type: application/json
Cache-Control: no-cache

{
	"email": "example@mail.com",
	"password": "password"
}
```

### Success response example

```json
{
    "token": "65057f8d11ed3a8ab028f0e27d553e0ece873b9e"
}
```

### Failed response example

```json
{
    "errors": {
        "password": [
            "This field is required."
        ],
        "email": [
            "This field is required."
        ]
    }
}
```

## POST /api/v1/sign_up/ - User's creation

Creates a new user and a Token object. Returns token.

### Request parameters

* `email` - type: `string` - new user's email
* `password` - type: `string` - new user's password

### Response parameters

* `token` - encrypted authorization token

### Errors - status `400`

* email - `This field is required`, `Already present`
* password - `This field is required`

### Request examples

```json
POST /api/v1/sign_up/ HTTP/1.1
Host: 0.0.0.0:8080
Content-Type: application/json
Cache-Control: no-cache

{
	"email": "example@mail.com",
	"password": "password"
}
```

### Success response example

```json
{
    "token": "65057f8d11ed3a8ab028f0e27d553e0ece873b9e"
}
```

### Failed response example

```json
{
    "errors": {
        "password": [
            "This field is required."
        ],
        "email": [
            "This field is required."
        ]
    }
}
```


## POST /api/v1/restore_password/ - Restore of user's password

Start reset password procedure. Send mail with instructions for password resetting.

### Request parameters

* `email` - type: `string` - new user's email

### Response parameters

* `message` - Message about success mail sending

### Errors - status `400`

* email - `This field is required`, `There is no such user`

### Request examples

```json
POST /api/v1/restore_password/ HTTP/1.1
Host: 0.0.0.0:8080
Content-Type: application/json
Cache-Control: no-cache

{
	"email": "example@mail.com"
}
```

### Success response example

```json
{
	"message": "Mail was succesfully sended"
}
```

### Failed response example

```json
{
    "errors": {
        "email": [
            "There is no such user"
        ]
    }
}
```

## POST /api/v1/reset_password/ - Setting new password

Set new user's password.

### Request parameters

* `password` - type: `string` - new password
* `password_confirmation` - type: `string` - confirmation of the new password
* `token` - type: `string` - generated token for defining the user

### Response parameters

* `message` - Message about success mail sending

### Errors - status `400`

* password - `This field is required`
* password_confirmation - `This field is required`, `Does not match password`
* token - `This field is required`


### Request examples

```json
POST /api/v1/reset_password/ HTTP/1.1
Host: 0.0.0.0:8080
Content-Type: application/json
Cache-Control: no-cache

{
	"password": "password",
	"password_confirmation": "password",
	"token": "ABCD"
}
```

### Success response example

```json
{
	"message": "Your password was succesfully restored"
}
```

### Failed response example

```json
{
    "errors": {
        "password": [
            "This field is required"
        ],
        "password_confirmation": [
        	  "This field is required"
        ]
    }
}
```

## GET /api/v1/current_user/ - Receiving current user information

**REQUIRES AUTHENTICATION**

Get authorized user information

### Request example

```json
GET /api/v1/current_user/ HTTP/1.1
Host: 0.0.0.0:8080
Content-Type: application/json
Authorization: Token 65057f8d11ed3a8ab028f0e27d553e0ece873b9e
Cache-Control: no-cache
```

### Success response example


```json
{
    "current_user": {
        "id": 13,
        "first_name": "",
        "last_name": "",
        "email": "vforvad@gmail.com"
    }
}
```

### Failed response example

```json
{
    "detail": "Authentication credentials were not provided."
}
```