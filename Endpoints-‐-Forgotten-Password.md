# Forgotten Password

The forgotten password process allows a user to request a password reset and then securely change their password using the reset token and verification code sent to their email address.

The process consists of two main API steps:

1. **Request Password Reset** — requests a password reset email for the user's account.
2. **Validate Password Reset** — validates the reset token and verification code and changes the user's password.

---

# 1. Request Forgotten Password

Initiates the forgotten password process for a user.

If an account exists for the supplied email address, a password reset email is sent containing a password reset token.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/forgotten-password` |

## Request Body

```json
{
  "email": "user@example.com"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | Yes | The email address associated with the user's account. |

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

```text
If an account exists for that email, a reset link has been sent.
```

If the account exists, the user receives an email containing a password reset token.

### Authentication Failure

**HTTP 401 Unauthorized**

If the supplied email does not correspond to an account:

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

---

# 2. Password Reset Email

After a successful forgotten password request, the user receives an email containing a password reset token.

An example token is:

```text
st2kNb83x9BdSX2Vx73Jtcrg70Gk4/jFGQquJL9mj4Y=
```

The token is required when calling the `/forgotten-password/reset/validate` endpoint.

The user will also receive a verification code as part of the password reset process.

---

# 3. Validate Password Reset

Validates the password reset request and changes the user's password.

The request requires the reset token, email address, new password, verification code, and IP address.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/forgotten-password/reset/validate` |

## Request Body

```json
{
  "token": "st2kNb83x9BdSX2Vx73Jtcrg70Gk4/jFGQquJL9mj4Y=",
  "email": "user@example.com",
  "newPassword": "NewPassword123!",
  "code": "410710",
  "ipAddress": "192.168.1.100"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `token` | string | Yes | The Base64-encoded password reset token received by email. |
| `email` | string | Yes | The email address associated with the account. |
| `newPassword` | string | Yes | The new password for the account. Must be at least 8 characters long. |
| `code` | string | Yes | The verification code received as part of the password reset process. |
| `ipAddress` | string | Yes | The IP address associated with the password reset request. Must be a valid IP address. |

## Validation

| Field | Validation |
|------|------------|
| `token` | Required and must be a valid Base64 value representing exactly 32 bytes. |
| `email` | Required and must be a valid email address. |
| `newPassword` | Required and must be at least 8 characters long. |
| `code` | Required and must be at least 6 characters long. |
| `ipAddress` | Required and must be a valid IP address. |

### Token Validation

The reset token must:

- Be provided.
- Be a valid Base64 string.
- Decode to exactly 32 bytes.

For example:

```text
st2kNb83x9BdSX2Vx73Jtcrg70Gk4/jFGQquJL9mj4Y=
```

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Password not provided | `Password is required.` |
| Password less than 8 characters | `Password must be at least 8 characters.` |
| Code not provided | `Code is required.` |
| Code less than 6 characters | `Code must be 6 characters.` |
| Invalid IP address | `'{PropertyValue}' is not a valid IP address.` |

## Response

### Success

**HTTP 200 OK**

```text
Password successfully changed.
```

After the password has been successfully changed, the user also receives an email confirming that their password has been changed.

### Authentication Failure

**HTTP 401 Unauthorized**

If the password reset credentials are invalid:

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

---

# Forgotten Password Flow

The complete forgotten password process is:

1. The user submits their email address to `POST /forgotten-password`.
2. The API validates the email address.
3. If the account exists, a password reset email is sent.
4. The email contains a password reset token and verification code.
5. The user provides the token, email, new password, verification code, and IP address to `POST /forgotten-password/reset/validate`.
6. The API validates the supplied details.
7. If successful, the user's password is changed.
8. A confirmation email is sent to notify the user that their password has been changed.

## Summary

| Step | Endpoint | Purpose |
|------|----------|---------|
| 1 | `POST /forgotten-password` | Initiates the password reset process and sends the reset email. |
| 2 | Email | Provides the password reset token and verification code to the user. |
| 3 | `POST /forgotten-password/reset/validate` | Validates the reset details and changes the user's password. |
| 4 | Email | Confirms that the password has been successfully changed. |