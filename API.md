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
  "email": "first.last@stud.noroff.no", // Required
  "password": "UzI1NiIsInR5cCI", // Required
  "avatar": "https://img.service.com/avatar.jpg" // Optional
}
```