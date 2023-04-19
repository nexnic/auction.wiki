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

### Authorization header 

Example of sending Authorization header.

```
const options = {
  headers: {
    Authorization: 'Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....',
  },
}
 
const response = await fetch(`${API_BASE_URL}/auction/listings`, options)
const data = await response.json()
```

## Listings

This endpoint allow you to create, read, delete and update listings
They are created by User and they can bid on other bid,

This sortable endpoint. you can use the limit and offset query parameters to paginate that result you can also use the sort and sortOrder query. paramenters to sort the results. 

### The Listing model 

**Properties**

```
id //String 
``` 
The unique identifier for listing.

```
title //String
```
The title of the listing.

```
description //string
```
The description of the listing.

```
tags //array
```
A string array of tags for the listing.

```
media //array 
```
A strings array of media URLs for the listing. 

```
created //String
```
The date the listing was last updated.

```
updated //string
```
The data the listing was last updated.

```
endsAt //String
```

```
_count //object
```
A JSON object containing the number of bids for the listing.


### Query parameters 

Not all of the properties of a post are retyrned by default. You can use the following optional query parameters to include additional properties in the response 

**Parameter**

```
_seller //boolean
```
A JSON Object containing the seller name, email and avatar

```
_bids //boolean
```
An array of objects. containing bids for the listing. Each bid consists of an id, amount, bidderName and created date. 

Exempal 

```
{
  "id": "string",
  "title": "string",
  "description": "string",
  "tags": ["string"],
  "media": ["https://url.com/image.jpg"],
  "created": "2020-01-01T00:00:00.000Z",
  "updated": "2020-01-01T00:00:00.000Z",
  "endsAt": "2020-01-01T00:00:00.000Z",
  "seller": {
    "name": "string",
    "email": "user@example.com",
    "avatar": "https://url.com/image.jpg"
  },
  "bids": [
    {
      "id": "string",
      "amount": 0,
      "bidderName": "string",
      "created": "2020-01-01T00:00:00.000Z"
    }
  ],
  "_count": {
    "bids": 0
  }
}
```

### Filtering 

You can filter for active listings by using the _active query flag.

You can filter based on an entry in the tags array by using the _tag query flag. you may only filter by one tags at a time. 

**Parameters**

```
_tag //String 
```
if set, the results will be filered by this tag.

```
_active //String 
```
if set to `true` only active posts will be returned.

One example of query filtering for active listing with the my_tag tag.

```
GET /auction/listings?_tag=my_tag&_active=true
```

This endpoint will return all listing in an array 

**Response**

```
[
  {
    "id": "string",
    "title": "string",
    "description": "string",
    "tags": ["string"],
    "media": ["https://url.com/image.jpg"],
    "created": "2020-01-01T00:00:00.000Z",
    "updated": "2020-01-01T00:00:00.000Z",
    "endsAt": "2020-01-01T00:00:00.000Z",
    "_count": {
      "bids": 0
    }
  },
  {
    "id": "string",
    "title": "string",
    "description": "string",
    "tags": ["string"],
    "media": ["https://url.com/image.jpg"],
    "created": "2020-01-01T00:00:00.000Z",
    "updated": "2020-01-01T00:00:00.000Z",
    "endsAt": "2020-01-01T00:00:00.000Z",
    "_count": {
      "bids": 0
    }
  }
  // ...
]

```

### Single entry 

```
GET /auction/listing/<id>
```

This endpoint will only return a singel listing 

**Response**
```
{
  "id": "string",
  "title": "string",
  "description": "string",
  "tags": ["string"],
  "media": ["https://url.com/image.jpg"],
  "created": "2020-01-01T00:00:00.000Z",
  "updated": "2020-01-01T00:00:00.000Z",
  "endsAt": "2020-01-01T00:00:00.000Z",
  "_count": {
    "bids": 0
  }
}
```

### Create entry 

POST /auction/listings

This endpoint allows for the creation of a new listing. The title and endsAt properties are required, but we recommend including the description and media properties as well.

**Request**
```
{
  "title": "string", // Required
  "description": "string", // Optional
  "tags": ["string"], // Optional
  "media": ["https://url.com/image.jpg"], // Optional
  "endsAt": "2020-01-01T00:00:00.000Z" // Required - Instance of new Date()
}
```

**Response**
```
{
  "id": "string",
  "title": "string",
  "description": "string",
  "tags": ["string"],
  "media": ["https://url.com/image.jpg"],
  "created": "2020-01-01T00:00:00.000Z",
  "updated": "2020-01-01T00:00:00.000Z",
  "endsAt": "2020-01-01T00:00:00.000Z",
  "_count": {
    "bids": 0
  }
}
```

### Update Entry 

```
PUT /auction/listings/<id>
```

This endpoint allows for the updating of a listing.

**Request**

```
{
  "title": "string", // Optional
  "description": "string", // Optional
  "tags": ["string"], // Optional
  "media": ["https://url.com/image.jpg"] // Optional
}
```

### Delete entry

```
DELETE /auction/listings/<id>
```

This endpoint deletes an entry based on its id and returns nothing

### Bid on entry
```
POST /auction/listings/<id>/bids
```
This endpoint allows for the creation of a new bid on a listing 

**Request**
```
{
  "amount": 0
}
```

**Response**
```
{
  "id": "string",
  "title": "string",
  "description": "string",
  "tags": ["string"],
  "media": ["https://url.com/image.jpg"],
  "created": "2020-01-01T00:00:00.000Z",
  "updated": "2020-01-01T00:00:00.000Z",
  "endsAt": "2020-01-01T00:00:00.000Z",
  "_count": {
    "bids": 0
  }
}
```

##Profiles 

### Properties 

```
name //String
```
The unique name of the profile.

```
email //String
```
The email address of the profile.

```
avatar //string
```
The URL of the profile avatar image.

```
credits //integer 
```
The number of credits the profile has.

```
wins //array
```
A string array of ids of the listings the profile has won.

```
_count //object
```
A JSON object containing the number of listings for the profile

### Query Parameters 

**Parameters

```
_listings //boolean
```
if set to `true`, returns the listings that belong to the profile. 

Example with all optional 

```
{
  "name": "string",
  "email": "user@example.com",
  "avatar": "https://url.com/image.jpg",
  "credits": 0,
  "wins": ["string"],
  "listings": [
    {
      "id": "string",
      "title": "string",
      "description": "string",
      "media": ["https://url.com/image.jpg"],
      "created": "2020-01-01T00:00:00.000Z",
      "updated": "2020-01-01T00:00:00.000Z",
      "endsAt": "2020-01-01T00:00:00.000Z"
    }
  ],
  "_count": {
    "listings": 0
  }
}
```

### All entries 

```
GET /auction/profiles 
```

**Response**
```
[
  {
    "name": "string",
    "email": "user@example.com",
    "avatar": "https://url.com/image.jpg",
    "credits": 0,
    "wins": ["string"],
    "_count": {
      "listings": 0
    }
  },
  {
    "name": "string",
    "email": "user@example.com",
    "avatar": "https://url.com/image.jpg",
    "credits": 0,
    "wins": ["string"],
    "_count": {
      "listings": 0
    }
  }
]
```

### Single entry

```
GET /auction/profiles/<name>

This endpoint returns a single registered profile 

**Response**

```
{
  "name": "string",
  "email": "user@example.com",
  "avatar": "https://url.com/image.jpg",
  "credits": 0,
  "wins": ["string"],
  "_count": {
    "listings": 0
  }
}
```

### Update entry media 

```
PUT /auction/profiles/<name>/media
```
This endpoint allow for profile avatar images to be set or changed

**Request**
```
{
   "avatar": "https://url.com/image.png" // Required
}

**Request**
```
{
  "name": "string",
  "email": "user@example.com",
  "avatar": "https://url.com/image.jpg",
  "credits": 0,
  "wins": ["string"],
  "_count": {
    "listings": 0
  }
}
```

### All listings by profile

```
GET /auction/profiles/<name>/listings
```

This endpoint return all listings created by profile

**Response**
```
[
  {
    "id": "string",
    "title": "string",
    "description": "string",
    "media": ["https://url.com/image.jpg"],
    "tags": ["string"],
    "created": "2020-01-01T00:00:00.000Z",
    "updated": "2020-01-01T00:00:00.000Z",
    "endsAt": "2020-01-01T00:00:00.000Z",
    "_count": {
      "bids": 0
    }
  },
  {
    "id": "string",
    "title": "string",
    "description": "string",
    "media": ["https://url.com/image.jpg"],
    "tags": ["string"],
    "created": "2020-01-01T00:00:00.000Z",
    "updated": "2020-01-01T00:00:00.000Z",
    "endsAt": "2020-01-01T00:00:00.000Z",
    "_count": {
      "bids": 0
    }
  }
  // ...
]
```

