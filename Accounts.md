### Meta
Account handling happens on a different server from all of the other activities – either `localhost:5000` in development or `identity.gmbuddy.com` in production. This is to pretend like it is more secure, but really it is just how it is and because I wanted to decouple accounts from the rest of the API.

As with all other services, form data is taken in as `form-data`, `x-www-form-urlencoded`, or `application/json` (urlencoded is preferred). Also as with all other services, responses are returned in JSON and use relevant status codes whenever possible.

### Create an account
**URL**: `POST /accounts/register`

**Form data**:
- *Email*: required, string
- *Password*: required, string
- *FirstName*: required, string
- *LastName*: required, string

**Return**
- *accessToken*: string
- *expiresIn*: int

### Login
**URL**: `POST /accounts/login`

**Form data**:
- *Email*: required, string
- *Password*: required, string

**Return**
- *accessToken*: string
- *expiresIn*: int