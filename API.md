Welcome to the Spectacle API.

# API Endpoint
All calls are made on the API endpoint:

    https://api-prod.spectacleapp.lol

# API Authentication
All calls require either a public API key or a private API key.  Private API
keys are required to modify balances of any users.  Public API keys can be used
to retrieve balances of a specificed user.

## Private API Key
The private API keys is required for all balance changes.  This key should not be
sent to clients.  It can also be used in all other requests, along with user_ids.
The header `X-Spectacle-Private-Key` is used for the private API key, or the
post parameter `spectacle_private_key`.

#### Header example
```
POST /app/1/grant/spectacle_token HTTP/1.1
Host: api.spectacle-server.com
Browser-Agent: curl/7.84.0
Accept: */*
Content-Type: application/json
Content-Length: 37
X-Spectacle-Private-Key: sp_private_98767543210abcd

{ "user_id": "12345", "amount": 100 }
```

## Public API Key
Public API keys can be presented in the query string or as a custom header.
The header `X-Spectacle-Public-Key` is used for the public API key, or the query
parameter `spectacle_public_key`. All requests with the public API key use `user_session_key`s.
`user_session_key` can only be created with the private API key.

#### Header example
```
GET /app/1/balance/spectacle_token?user_session_key=xxxz HTTP/1.1
Host: api.spectacle-server.com
Browser-Agent: curl/7.84.0
Accept: */*
X-Spectacle-Public-Key: sp_pub_1234567890abcd

```

#### Query example
```
GET /app/1/balance/spectacle_token?user_session_key=123&spectacle_public_key=sp_pub_123456 HTTP/1.1
Host: api.spectacle-server.com
Browser-Agent: curl/7.84.0
Accept: */*

```

# Single Balance Request
Gets the balance of a specified currency.  Fastest way to get a balance and
should be preffered over the bulk balance request for app display of a single
value. This endpoint requires a public API key.

    GET /app/1/balance/:currency_id

## Request Parameters

**user_id** - _string_ - (with private key) The GUID for the user to check a balance

**user_session_key** - _string_ - (with public key) The session key for the user to check a balance

**currency_id** - _string_ - The ID of the currency to retrieve, i.e. `spectacle_token`

## Response
The API responds with the following depending on the result.

#### Success
Returns the balance list.

```json
{
  "spectacle_token": 1000
}
```

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 403 Forbidden

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error


# Bulk Balance Request
Gets all the balances for the specified user.  This endpoint requires a public API key.

    GET /app/1/balance

## Request Parameters

**user_id** - _string_ - The GUID for the user to check a balance

**user_session_key** - _string_ - (with public key) The session key for the user to check a balance

## Response
The API responds with the following depending on the result.

#### Success
Returns the balance list.

```json
{
  "spectacle_token": 1000,
  "appx_custom_token": 10
}
```

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 403 Forbidden

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error

# Create User Session
Creates a user session key for the specificed user_id.
This endpoint requires a private API key.

    POST /app/1/user_session

## Request Parameters

**user_id** - _string_ - The GUID for the user.

**user_session_key** - _string_ - The user session key, should be a high entropy secret, at least 32 characters long.

**replace** - _boolean_ - (optional) Removes all other user_session_key's for the specified user.

## Response
The API responds with the following depending on the result.

#### Success
Returns 200 OK on success.

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 401 Forbidden

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error

# Delete User Session
Removes all user_session_keys that are associated with the specified user.
This endpoint requires a private API key.

    DELETE /app/1/user_session

## Request Parameters

**user_id** - _string_ - The GUID for the user.

## Response
The API responds with the following depending on the result.

#### Success
Returns 200 OK on success.

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 401 Forbidden

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error

# Grant Currency
Grants the specificed currency to the user.
This endpoint requires a private API key.

    POST /app/1/grant/:currency_id

## Request Parameters

**currency_id** - _string_ - The ID of the currency to issue, i.e. `spectacle_token`

**user_id** - _string_ - The GUID for the user to app currency.

**amount** - _number_ - The number of tokens to grant to the user.  Must be positive.

*optional* Taxonomy event properties

## Response
The API responds with the following depending on the result.

#### Success
Returns 200 OK on success.

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 401 Forbidden

#### Not Found
Currency not found.  Check your `currency_id`.

     HTTP/1.1 404 Not Found

#### Payment Required
Your account is not allowed to issue that currency based on policy.

     HTTP/1.1 402 Payment Required

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error

# Consume Currency
Consumes the specificed currency from the user.
This endpoint requires a private API key.

    POST /app/1/consume/:currency_id

## Request Parameters

**currency_id** - _string_ - The ID of the currency to issue, i.e. `spectacle_token`

**user_id** - _string_ - The GUID for the user to app currency.

**amount** - _number_ - The number of tokens to consume from the user.  Must be positive.

*optional* Taxonomy event properties.

## Response
The API responds with the following depending on the result.

#### Success
Returns 200 OK on success.

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 401 Forbidden

#### Not Found
Currency not found.  Check your `currency_id`.

     HTTP/1.1 404 Not Found

#### Payment Required
Your account is not allowed to consume that currency based on policy.

     HTTP/1.1 402 Payment Required

#### Insufficent Balance
User does not have that amount of the `currency_id`

     HTTP/1.1 412 Precondition Failed

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error

# Revoke Currency
Revokes the specificed currency from the user.  Should be used to reverse a grant.
This endpoint requires a private API key.

    POST /app/1/revoke/:currency_id

## Request Parameters

**currency_id** - _string_ - The ID of the currency to issue, i.e. `spectacle_token`

**user_id** - _string_ - The GUID for the user to app currency.

**amount** - _number_ - The number of tokens to revoke from the user.  Must be positive.

*optional* Taxonomy event properties.

## Response
The API responds with the following depending on the result.

#### Success
Returns 200 OK on success.

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 401 Forbidden

#### Not Found
Currency not found.  Check your `currency_id`.

     HTTP/1.1 404 Not Found

#### Payment Required
Your account is not allowed to revoke that currency based on policy.

     HTTP/1.1 402 Payment Required

#### Insufficent Balance
User does not have that many of the specified currency.

     HTTP/1.1 412 Precondition Failed

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error

# Refund Currency
Refunds the specificed currency from the user.  Should be used to reverse a consume.
This endpoint requires a private API key.

    POST /app/1/refund/:currency_id

## Request Parameters

**currency_id** - _string_ - The ID of the currency to issue, i.e. `spectacle_token`

**user_id** - _string_ - The GUID for the user to app currency.

**amount** - _number_ - The number of tokens to refund to the user.  Must be positive.

*optional* Taxonomy event properties.

## Response
The API responds with the following depending on the result.

#### Success
Returns `200 OK` on success.

#### Bad Request
Bad request.  Check your request parameters.

     HTTP/1.1 400 Bad Request

#### Auth Failure
Bad API key. Verify your API key.  Productions clients should treat this as a fatal error.

     HTTP/1.1 401 Forbidden

#### Not Found
Currency not found.  Check your `currency_id`.

     HTTP/1.1 404 Not Found

#### Payment Required
Your account is not allowed to refund that currency based on policy.

     HTTP/1.1 402 Payment Required

#### All other error codes.
Internal server error. Clients should treat these as soft errors.

     HTTP/1.1 500 Internal Server Error

# Event Taxonomy Properties
All POST calls can have these optional taxonomy properties for analytics.
Please see your product manager for definition of what to put in each
field for the particular event.

**kingdom** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**phylum** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**class** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**order** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**family** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**genus** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**species** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**float1**  - _number_ - (optional) Value for the event.

**float2** - _number_ - (optional) Value for the event.

**float3** - _number_ - (optional) Value for the event.

**float4** - _number_ - (optional) Value for the event.
