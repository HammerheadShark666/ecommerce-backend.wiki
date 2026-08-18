# Registration

The registration process consists of three main steps:

1. **Register** — creates the registration request and sends a 6-digit verification code to the user's email address.
2. **Verify Email** — validates the verification code supplied by the user and completes email verification.
3. **Request Verification Email** — allows the user to request another verification email if required.

---

# 1. Register

Initiates the user registration process. Once the registration request has been successfully submitted, a 6-digit verification code is sent to the user's email address.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/register` |

## Request Body

```json
{
  "email": "user@example.com",
  "password": "Password123!",
  "confirmPassword": "Password123!",
  "firstName": "John",
  "lastName": "Smith",
  "phoneNumber": "07123456789"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | Yes | The user's email address. Must be a valid email address and cannot contain whitespace. |
| `password` | string | Yes | The user's password. Must be at least 8 characters long. |
| `confirmPassword` | string | Yes | Must be at least 8 characters long and match the `password` field. |
| `firstName` | string | Yes | The user's first name. Maximum 100 characters. |
| `lastName` | string | Yes | The user's last name. Maximum 100 characters. |
| `phoneNumber` | string | No | The user's phone number. |

## Validation

| Field | Validation |
|------|------------|
| `email` | Required, must be a valid email address, and must not contain whitespace. |
| `password` | Required and must be at least 8 characters long. |
| `confirmPassword` | Required, must be at least 8 characters long, and must match `password`. |
| `firstName` | Required and must be no more than 100 characters. |
| `lastName` | Required and must be no more than 100 characters. |

## Response

### Success

**HTTP 200 OK**

```text
Registration initiated successfully. Email sent to verify email.
```

A 6-digit verification code is sent to the email address supplied during registration.

The user must provide this code to the `/register/verify-email` endpoint to complete email verification.

### Email Already Exists

**HTTP 409 Conflict**

If an account already exists using the supplied email address, the API returns:

```text
An account with this email already exists.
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

# 2. Verify Registration Email

Verifies the user's email address using the 6-digit verification code received by email.

Once successfully verified, the user receives a confirmation email indicating that registration has been completed.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/register/verify-email` |

## Request Body

```json
{
  "email": "user@example.com",
  "code": "410710"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | Yes | The email address used during registration. |
| `code` | string | Yes | The 6-digit verification code received by email. |

## Validation

| Field | Validation |
|------|------------|
| `email` | Required, must be a valid email address, and must not contain whitespace. |
| `code` | Required and must be exactly 6 characters long. |

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Email contains whitespace | `Email is not valid.` |
| Code not provided | `Code is required.` |
| Code is not 6 characters | `Code must be 6 characters.` |

## Response

### Success

**HTTP 200 OK**

```text
Registration email verified
```

After successful verification, a confirmation email is also sent to the user.

### Authentication Failure

**HTTP 401 Unauthorized**

If the supplied credentials or verification details are invalid:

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

# 3. Request Verification Email

Allows a user to request another registration verification email if they have not yet verified their email address.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/request-verify-email` |

## Request Body

```json
{
  "email": "user@example.com"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | Yes | The email address associated with the registration. |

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

### Verification Email Sent

**HTTP 200 OK**

```text
Send verify registration email initiated successfully.
```

A new verification email is sent to the supplied email address.

### Registration Already Verified

**HTTP 200 OK**

```text
Registration has already been verified.
```

This indicates that the user's registration email has already been successfully verified, so another verification email is not required.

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

---

# Registration Flow

The complete registration process is:

1. The user submits their details to `POST /register`.
2. The API validates the registration details.
3. If the email is already registered, a `409 Conflict` response is returned.
4. If registration is successful, a 6-digit verification code is sent to the user's email address.
5. The user submits the email address and verification code to `POST /register/verify-email`.
6. The API validates the verification code.
7. If successful, the email is verified and a registration confirmation email is sent.
8. If the user does not receive the verification email, they can request another one using `POST /request-verify-email`.

## Summary

| Step | Endpoint | Purpose |
|------|----------|---------|
| 1 | `POST /register` | Initiates registration and sends the verification code. |
| 2 | `POST /register/verify-email` | Verifies the email using the 6-digit code. |
| 3 | `POST /request-verify-email` | Requests another verification email. |