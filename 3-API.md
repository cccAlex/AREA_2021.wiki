# What's a RESTful API?
>A RESTful API is an architectural style for an application program interface (API) that uses HTTP requests to access and use data.

>That data can be used to `GET`, `PUT`, `POST` and `DELETE` data types, which refers to the reading, updating, creating and deleting of operations concerning resources.

>Our API only accepts one data format: `application/x-www-form-urlencoded` so make sure to double check when you POST data to the server.

# API endpoints
### Base URL
```
The base URL is: http://localhost:8080/api/
```

## Authentification
Routes marked with the <img alt="Maintenance" src="https://img.shields.io/badge/auth-required-red?style=flat-square" /> label require a valid access token.

The token should be included in the header of requests to the API.

`Authorization: Bearer {{token}}`

`{{token}}` should be replaced with your access token. ℹ️ 

### Signing In
Sign in to your account and get access token.
> **HTTP Request**

`POST /signIn`

> **Parameters**

| Name | Type | Description | Required? |
| --- | --- | --- | :---: |
| `username`| string | account username | ✔️ |
| `password` | string | password | ✔️ |

> **Response format**
```json
{
    "status": true,
    "data": {
        "_id": "1",
        "email": "github@github.github",
        "username": "github",
        "confirmed": false,
        "token": "your_access_token"
    }
}
```

### Signing Up
Create an account.
> **HTTP Request**

`POST /signUp`

> **Parameters**

| Name | Type | Description | Required? |
| --- | --- | --- | :---: |
| `email`| string | email **required**| ✔️ |
| `username` | string | username | ✔️ |
| `password` | string | password | ✔️ |

> **Response format**
```json
{
    "status": true,
    "data": {
        "_id": "1",
        "email": "github@github.github",
        "username": "github",
        "confirmed": false,
        "token": "your_access_token"
    }
}
```

### Get google oauth2 URL
Get link to authentificate with Google, after clicking the link, google should return you a `code` that you can use to login with google (i.e the route down there)
> **HTTP Request**

`GET /getGoogleAuthURL`

> **Response format**
```json
{
    "status": true,
    "data": {
        "url": "https://accounts.google.com/o/oauth2/v2/auth?[...]"
    }
}
```

### Sign in with Google
Sign in with Google using the code provided with Google Auth Oauth2 url.
> **HTTP Request**

`POST /signWithGoogle`

> **Parameters**

| Name | Type | Description | Required ? |
| --- | --- | --- | :---: |
| `state`| string | state | ✔️ |
| `code` | string | google oauth2 code | ✔️ |

> **Response format**
```json
{
    "status": true,
    "data": {
        "_id": "1",
        "email": "github@github.github",
        "username": "github",
        "confirmed": false,
        "token": "your_access_token"
    }
}
```


## Misc (get additionnal information)
Additionnal information about the API and the supported services.
> **HTTP Request**

`GET localhost:8080/about.json`

> **Response format**
```json
{
    "client": {
        "host": "11.11.11.11"
    },
    "server": {
        "current_time": 1615049574111,
        "services": [
            {
                "name": "Spotify",
                "actions": [
                    {
                        "name": "spotifyLikeSong",
                        "description": "The user likes a song on spotify"
                    }
                ]
            },
            {
                "name": "Youtube",
                "actions": [
                    {
                        "name": "youtubeGetNewestVideo",
                        "description": "Get newest video of a specific youtube channel"
                    },
                    {
                        "name": "youtubeGetSubscribersCount",
                        "description": "Set a milestone of subscribers for your channel"
                    },
                    {
                        "name": "youtubeGetTotalViewsCount",
                        "description": "Set a milestone of total views for your channel"
                    }
                ]
            },
            {
                "name": "Weather",
                "actions": [
                    {
                        "name": "checkRaining",
                        "description": "Check if its raining in the specified city"
                    }
                ]
            },
            {
                "name": "Discord",
                "reactions": [
                    {
                        "name": "discordSendgMessage",
                        "description": "Sends a message depending on the action to the discord channel (discord webhookURL)"
                    }
                ]
            },
            {
                "name": "Mail",
                "reactions": [
                    {
                        "name": "areaBotMailer",
                        "description": "Sends a mail depending on the action to your email/specified email"
                    }
                ]
            }
        ]
    }
}
```