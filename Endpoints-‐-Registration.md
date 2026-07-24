# Register

Creates a new customer account for the eCommerce platform.

## Endpoint - /register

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
| `email` | string | Yes | User's email address. Must be a valid email format and cannot contain whitespace. |
| `password` | string | Yes | User's password. Minimum length of 8 characters. |
| `confirmPassword` | string | Yes | Must match the value of `password`. Minimum length of 8 characters. |
| `firstName` | string | Yes | User's first name. |
| `lastName` | string | Yes | User's last name. |
| `phoneNumber` | string | Yes | User's contact phone number. |

## Validation

The following validation rules are applied before a user account is created:

| Field | Validation |
|------|------------|
| `email` | Required, must be a valid email address, and must not contain any whitespace. |
| `password` | Required, minimum length of 8 characters. |
| `confirmPassword` | Required, minimum length of 8 characters, and must exactly match `password`. |
| `firstName` | Required, maximum length of 100 characters. |
| `lastName` | Required, maximum length of 100 characters. |

## Response

### Success

**HTTP 200 OK**

The account has been created successfully.

## Validation Errors

The API may return one or more of the following validation messages if the request is invalid:

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Email contains whitespace | `Email is not valid.` |
| Password not provided | `Password is required.` |
| Password less than 8 characters | `Password must be at least 8 characters.` |
| Confirm password not provided | `Confirm password is required.` |
| Confirm password less than 8 characters | `Confirm password must be at least 8 characters.` |
| Passwords do not match | `Passwords do not match.` |
| First name less than or equal to 100 characters | `First name must be at most 100 characters.` |
| Last name less than or equal to 100 characters | `Last name must be at most 100 characters.` |

## Notes

- Both `password` and `confirmPassword` must contain the same value.
- The endpoint validates the request before attempting to create the account.
- Clients should ensure all required fields are supplied and meet the validation requirements before submitting the request.

## Endpoint - /register/verify-email

Verifies a user's email address by validating the verification code sent during registration.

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
| `code` | string | Yes | The email verification code sent to the user's email address. |

## Validation

The following request validation is performed before processing:

| Field | Validation |
|------|------------|
| `email` | Required, must be a valid email address, and must not contain any whitespace. |
| `code` | Required and must be exactly 6 characters long. |

The following business validation is then performed:

| Validation | Result |
|------------|--------|
| User exists with the supplied email address | Required |
| Verification code matches the stored code | Required |
| Verification code has not expired | Required |

If any validation fails, the request is rejected.

## Response

### Success

**HTTP 200 OK**

```json
{
  "success": true,
  "message": "Registration verified"
}
```

### Response Fields

| Field | Type | Description |
|------|------|-------------|
| `success` | boolean | Indicates whether the verification was successful. |
| `message` | string | A message describing the result of the operation. |

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Email contains whitespace | `Email is not valid.` |
| Code not provided | `Code is required.` |
| Code is not 6 characters | `Code must be 6 characters.` |

## Possible Errors

| Condition | Result |
|----------|--------|
| Verification code is invalid | Verification fails |
| Verification code has expired | `VerificationCodeExpiredException` is returned |
| Email and verification code do not match | Verification fails |

## Notes

- The verification code must match the one generated during registration.
- Verification codes are time-limited and cannot be used after they expire.
- Once successfully verified, the user's registration is completed and the account is activated.
 
## Endpoint - /register/request-verify-email 

Requests a new email verification code for a registered user whose email address has not yet been verified.

## Endpoint

| Method | Endpoint |
|--------|----------|
| `POST` | `/register/request-verify-email` |

## Request Body

```json
{
  "email": "user@example.com"
}
```

### Request Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | Yes | The email address of the account awaiting verification. |

## Validation

The following request validation is performed before processing:

| Field | Validation |
|------|------------|
| `email` | Required, must be a valid email address, and must not contain any whitespace. |

The following business validation is then performed:

| Validation | Result |
|------------|--------|
| User exists with the supplied email address | Required |
| User's email has not already been verified | Required |

If any validation fails, the request is rejected.

## Response

### Success

**HTTP 200 OK**

```json
{
  "message": "Send verify registration email initiated successfully."
}
```

### Response Fields

| Field | Type | Description |
|------|------|-------------|
| `message` | string | Confirms that the request to send a verification email has been initiated successfully. |

## Validation Errors

| Condition | Error Message |
|----------|---------------|
| Email not provided | `Email is required.` |
| Invalid email format | `Email is not valid.` |
| Email contains whitespace | `Email is not valid.` |

## Possible Errors

| Condition | Result |
|----------|--------|
| Email has already been verified | `RegistrationEmailAlreadyVerifiedException` is returned |
| No unverified account exists for the supplied email | Request fails |

## Notes

- This endpoint is intended for users who have registered but have not yet verified their email address.
- A new verification code is generated and sent to the user's email address.
- Verified accounts cannot request additional registration verification emails.