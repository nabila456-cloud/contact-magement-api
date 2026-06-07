# User Api Spec

## Register
Endpoint : POST /api/users

Request Body:

```json
{
  "username" : "cantik",
  "password" : "rahasia",
  "name" : "biwa cantik"
}
```

Response Body (Success):
```json
{
  "data" : "Ok"
}
```
Response Body (Failed):
```json
{
  "errors" : "username must not blank,???"
}
```


## Login

Endpoint : POST /api/auth/login

Request Body:

```json
{
  "username" : "cantik",
  "password" : "rahasia"
}
```

Response Body (Success):
```json
{
  "data" : {
    "Token" : "Token",
    "ExpiredAt" : 1246778899 // milliseconds
  }
}
```
Response Body (Failed): (401)
```json
{
  "errors" : "username or password is not found"
}
```

## Get User

Endpoint : GET /api/users/current

Request Header :

- X-API-TOKEN : TOKEN (Mandatory)

Response Body (Success):
```json
{
  "data" : {
    "username" : "cantik",
    "name" : "biwa cantik"
  }
}
```
Response Body (Failed): (401)
```json
{
  "errors" : "Unauthorized"
}
```

## Update User
Endpoint : PATCH /api/users/current

Request Header :

- X-API-TOKEN : TOKEN (Mandatory)

Request Body:
```json
{
  "username" : "cantik", // put if only want to update name
  "password" : "rahasia" // put if only want to update password
}
```

Response Body (Success):
```json
{
  "data" : {
    "Token" : "Token",
    "ExpiredAt" : 1246778899 // milliseconds
  }
}
```
Response Body (Failed): (401)
```json
{
  "errors" : "username or password is not found"
}
```

## Logout
Endpoint : DELETE /api/auth/logout

Request Header :

- X-API-TOKEN : TOKEN (Mandatory)

Response Body (Success):
```json
{
  "data" : "OK"
}
```