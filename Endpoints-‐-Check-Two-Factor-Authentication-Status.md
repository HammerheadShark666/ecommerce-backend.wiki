# Two-Factor Authentication Status

Retrieves the current two-factor authentication (2FA) status for a user.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `GET` | `/2fa/status` |

## Request

No request body is required.

The user's email address is supplied as a query parameter.

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `email` | string | Yes | The email address of the user whose 2FA status is being requested. |

### Example Request

```http
GET /2fa/status?email=user@example.com
```

## Validation

| Field | Validation |
|------|------------|
| `email` | Required, must be a valid email address, and must not contain whitespace. |

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Email contains whitespace | `Email is not valid.` |

## Response

### Success

**HTTP 200 OK**

```json
{
  "isEnabled": true
}
```

### Response Fields

| Field | Type | Description |
|------|------|-------------|
| `isEnabled` | boolean | Indicates whether 2FA is currently enabled for the user. |

The value will be:

- `true` — 2FA is enabled.
- `false` — 2FA is disabled.

### Authentication Failure

**HTTP 401 Unauthorized**

If the supplied credentials are invalid:

```text
The provided credentials are invalid.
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

## Notes

- The endpoint only retrieves the user's current 2FA status.
- The endpoint does not enable or disable 2FA.
- A `true` value indicates that the user will be required to complete 2FA during login.
- A `false` value indicates that 2FA is currently disabled for the user.