# Login

Authenticates a registered user using their email address and password.

If two-factor authentication (2FA) is enabled for the user, the endpoint returns a pending token which is used to complete the 2FA login process. Otherwise, a JWT token is returned and the user is authenticated.

A refresh token is also returned as a cookie when one is generated. The refresh token can be used to obtain a new JWT token when the current JWT expires.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/login` |

## Request Body

```json
{
  "email": "user@example.com",
  "password": "Password123!"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | Yes | The email address associated with the user's account. |
| `password` | string | Yes | The user's account password. Minimum length of 8 characters. |

## Validation

The following validation is performed before processing the login request:

| Field | Validation |
|------|------------|
| `email` | Required and must be a valid email address. |
| `password` | Required and must be at least 8 characters long. |

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Password not provided | `Password is required.` |
| Password less than 8 characters | `Password must be at least 8 characters.` |

## Response
 
The response depends on whether two-factor authentication is enabled for the user.

### 2FA Required

**HTTP 200 OK**

When 2FA is enabled, the login is not completed immediately. The response contains a pending token and pending token ID, which are required to complete the 2FA authentication flow.

```json
{
  "requiresTwoFactor": true,
  "pendingToken": "eyJ...",
  "pendingTokenId": "..."
}
```

### Invalid Credentials Failure

**HTTP 401 Unauthorized**

A `401 Unauthorized` response is returned if the authentication fails.


### Validation Failure

**HTTP 400 Bad Request**

If the request fails validation, a response similar to the following is returned:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "email": [
      "Email is required.",
      "Email is not valid.",
      "Email is not valid."
    ]
  },
  "traceId": "00-4e70b9154157632e20ba1ccf7c026e5c-fad55ae9fd15b2a8-00"
}
```

---

### Response Fields

| Field | Type | Description |
|------|------|-------------|
| `requiresTwoFactor` | boolean | Indicates that the user must complete 2FA before authentication is completed. |
| `pendingToken` | string | Temporary token used during the 2FA authentication flow. |
| `pendingTokenId` | string | Identifier for the pending authentication request. |

### Login Successful

**HTTP 200 OK**

When 2FA is not enabled, the user is authenticated and a JWT token is returned.

```json
{
  "requiresTwoFactor": false,
  "jwtToken": "eyJ..."
}
```

### Response Fields

| Field | Type | Description |
|------|------|-------------|
| `requiresTwoFactor` | boolean | Indicates whether additional 2FA verification is required. |
| `jwtToken` | string | JWT authentication token used to authenticate subsequent API requests. |

## Refresh Token

When a refresh token is generated, it is returned as a **cookie** rather than as part of the JSON response body.

The refresh token is set using the configured refresh token expiry period.
 
### Refresh Token Details

| Property | Description |
|----------|-------------|
| Location | HTTP cookie |
| Value | Refresh token |
| Expiry | Configured using `RefreshTokenExpiryDays` |
| Purpose | Used to obtain a new JWT authentication token |

The refresh token is not included in the JSON response. It is provided to the client through the response cookie.

## Authentication Flow

1. Submit the user's email and password to `/login`.
2. If `requiresTwoFactor` is `false`, use the returned `jwtToken` for authenticated API requests.
3. If `requiresTwoFactor` is `true`, use the returned `pendingToken` and `pendingTokenId` to continue the 2FA authentication flow.
4. If a refresh token is generated, it is returned as a response cookie.
5. Once 2FA verification is successfully completed, a JWT token can be obtained for authenticated API requests.
6. When the JWT expires, the refresh token can be used to obtain a new JWT token.

## Notes

- A valid email address and password are required.
- Passwords must be at least 8 characters long.
- Users with 2FA enabled must complete the additional verification step before receiving their JWT authentication token.
- The `pendingToken` is temporary and should only be used to complete the 2FA authentication flow.
- The refresh token is provided as a cookie and is not included in the JSON response body.
- The refresh token expiry is controlled by the configured `RefreshTokenExpiryDays` setting.