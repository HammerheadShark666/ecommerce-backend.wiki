# Refresh Token

Refreshes an expired or expiring JWT authentication token using the refresh token stored in the client's cookie.

The refresh token is read from the request cookie, so no request body is required. If the refresh token is valid, a new JWT token and a new refresh token are returned.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/refresh-token` |

## Request

No request body is required.

The refresh token must be provided as a **cookie** with the request.

### Request Cookie

| Cookie | Required | Description |
|--------|----------|-------------|
| `RefreshToken` | Yes | The refresh token previously issued by the authentication endpoints. |

> The exact cookie name is determined by the application's cookie configuration.

### Example Request

```http
POST /refresh-token
Cookie: RefreshToken=<refresh-token>
```

## Validation

The following validation is performed before processing the request:

| Field | Validation |
|------|------------|
| `refreshToken` | Required. The refresh token must be present. |

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Refresh token not provided | `Refresh token is required.` |

## Response

### Success

**HTTP 200 OK**

A successful request returns a new JWT token and refresh token.

```json
{
  "refreshToken": "new-refresh-token",
  "jwtToken": "eyJ..."
}
```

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
| `refreshToken` | string | The newly generated refresh token. |
| `jwtToken` | string | The new JWT authentication token used for authenticated API requests. |

## Refresh Token Cookie

A **new refresh token is also sent as a response cookie**.

The newly generated refresh token replaces the previous refresh token stored by the client.

```http
Set-Cookie: RefreshToken=<new-refresh-token>; ...
```

The refresh token is therefore available in both the response model and as a cookie, with the cookie being used for subsequent refresh requests.

## Authentication Flow

1. The client makes a `POST` request to `/refresh-token`.
2. The existing refresh token is automatically sent as a cookie.
3. The API validates the refresh token.
4. If valid, a new JWT token is generated.
5. A new refresh token is generated.
6. The new refresh token is sent back as a response cookie.
7. The client uses the new JWT token for authenticated API requests.
8. The new refresh token is used for subsequent `/refresh-token` requests.

## Notes

- No request body is required.
- The refresh token must be supplied as a cookie.
- A valid refresh token is required to obtain a new JWT token.
- A new refresh token is issued and returned as a cookie after a successful refresh.
- The previous refresh token should no longer be used once it has been replaced.