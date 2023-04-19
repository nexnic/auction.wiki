# API 

## URL 

This is the Base URL For 

**Base_URL** https://nf-api.onrender.com/api/v1/

**END_POINT** 

1. /auction/listings
2. /auction/profiles
3. /auction/auth/register
4. /auction/auth/login

## API DATA

### Register
This is post request 
End_point: /auction/auth/register

name: Can't contain  punctuation symbols apart from underscore (_)

Email: The email value must be a valid stud.noroff.no or noroff.no email address.

Password: The password value must be at least 8 characters.

```
{
  "name": "my_username", // Required
  "email": "first.last@email.com", // Required
  "password": "UzI1NiIsInR5cCI", // Required
  "avatar": "https://img.service.com/avatar.jpg" // Optional
}
```

### Login 

End_Point: /auction/auth/login

This is Post request

Email: The email value must be a valid stud.noroff.no or noroff.no email address.
Password: The password value must be at least 8 characters.

Request 

```
{
  "email": "first.last@stud.noroff.no", // Required 
  "password": "UzI1NiIsInR5cCI" // Required 
}
```

Response
```
{
    "name": "my_username",
    "email": "first.last@stud.noroff.no",
    "credits": 1000,
    "avatar": "https://img.service.com/avatar.jpg",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....",
}
```

You can now use this accessToken for Bearer token Authorization header for all /auction endpoints.




