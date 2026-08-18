 # Verify Two-Factor Authentication

Completes the login process for a user who has two-factor authentication (2FA) enabled.

This endpoint validates the pending login token and the 2FA verification code. Once successfully verified, a JWT authentication token is returned and the refresh token is provided as a cookie.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/login/2fa/verify` |

## Request Body

```json
{
  "email": "user@example.com",
  "pendingToken": "pending-token-value",
  "code": "410710",
  "pendingTokenId": "00000000-0000-0000-0000-000000000000"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | Yes | The email address associated with the login attempt. |
| `pendingToken` | string | Yes | The temporary token returned by the `/login` endpoint when 2FA is required. |
| `code` | string | Yes | The 6-character 2FA verification code. |
| `pendingTokenId` | Guid | Yes | The unique identifier for the pending login request. |

## Validation

The following validation is performed before processing the request:

| Field | Validation |
|------|------------|
| `email` | Required and must be a valid email address. |
| `pendingToken` | Required and must be at least 8 characters long. |
| `pendingToken` | Must be less than 35 characters long. |
| `code` | Required and must be exactly 6 characters long. |

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Pending token not provided | `Pending token is required.` |
| Pending token less than 8 characters | `Pending token must be at least 8 characters.` |
| Pending token exceeds the maximum length | `Pending token must be less than 35 characters.` |
| Code not provided | `Code is required.` |
| Code is not 6 characters | `Code must be 6 characters.` |

> **Note:** The validator currently uses `MaximumLength(45)` while the validation message states that the pending token must be less than 35 characters. The actual enforced maximum is therefore 45 characters.

## Response

### Success

**HTTP 200 OK**

When the 2FA code is successfully verified, the endpoint returns a JWT authentication token.

```json
{
  "requiresTwoFactor": false,
  "token": "eyJ..."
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
| `requiresTwoFactor` | boolean | Indicates whether additional 2FA verification is required. This will be `false` after successful verification. |
| `token` | string | JWT authentication token used to authenticate subsequent API requests. |

## Refresh Token

When the 2FA verification is successful, a refresh token is also returned as a **cookie** rather than as part of the JSON response body.

The refresh token can be used to obtain a new JWT token when the current JWT expires.

### Refresh Token Details

| Property | Description |
|----------|-------------|
| Location | HTTP cookie |
| Value | Refresh token |
| Expiry | Configured using the application's refresh token expiry settings |
| Purpose | Used to obtain a new JWT authentication token |

The refresh token is not included in the JSON response. It is provided to the client through the response cookie.
 
## Authentication Flow

1. Submit the user's email and password to `/login`.
2. If 2FA is enabled, `/login` returns:
   - `pendingToken`
   - `pendingTokenId`
   - `requiresTwoFactor: true`
3. Obtain the 2FA verification code.
4. Submit the email, pending token, pending token ID, and 2FA code to `/login/2fa/verify`.
5. If the verification is successful, the endpoint returns a JWT token.
6. A refresh token is also provided as a response cookie.
7. Use the JWT token for authenticated API requests.
8. Use the refresh token to obtain a new JWT token when required.

## Notes

- This endpoint should only be called after `/login` indicates that 2FA is required.
- The `pendingToken` and `pendingTokenId` should come from the preceding `/login` request.
- The 2FA code must be exactly 6 characters long.
- A successful verification completes the authentication process.
- The JWT token is returned in the JSON response.
- The refresh token is returned separately as a cookie and is not included in the JSON response body.