# `POST` `/api/auth/login/`

## Overview

The login endpoint authenticates a user using:

- `email`
- `password`
- selected `role`
- optional `remember` flag

On success, it returns:

- JWT access token
- JWT refresh token
- authenticated user payload

---

## Request

**URL:** `/api/auth/login/`  
**Method:** `POST`  
**Access:** Public  

### Request body

```json
{
  "email": "user@example.com",
  "password": "P@ssw0rd123",
  "role": "startup",
  "remember": true
}
```

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `email` | string | yes | User email |
| `password` | string | yes | User password |
| `role` | string | yes | Role to log in as: `startup` or `investor` |
| `remember` | boolean | no | If `true`, extends token lifetime policy |

### Role behavior

Users may have:

- only `startup`
- only `investor`
- both roles

If a user has both roles, login succeeds for either selected role.

If the selected role is not available for that user, login fails with a generic `401 Unauthorized` response.

---

## Success response

### `200 OK`

```json
{
  "access": "<jwt-access-token>",
  "refresh": "<jwt-refresh-token>",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "role": "startup"
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `access` | string | JWT access token |
| `refresh` | string | JWT refresh token |
| `user.id` | integer | User ID |
| `user.email` | string | User email |
| `user.role` | string | Authenticated role used for this login |

---

## Error responses

### `400 Bad Request`

Returned when required fields are missing or invalid.

Example:

```json
{
  "role": ["This field is required."]
}
```

Other examples include invalid email format or malformed request body.

---

### `401 Unauthorized`

Returned when:

- email does not exist
- password is wrong
- user is inactive
- selected role does not match user permissions

Response is intentionally generic:

```json
{
  "detail": ["Invalid email or password."]
}
```

This prevents user/role enumeration.

---

### `429 Too Many Requests`

Returned when repeated failed login attempts trigger temporary lockout.

```json
{
  "detail": ["Too many failed attempts. Try again later."]
}
```

---

## Security behavior

### Generic authentication failure
The endpoint returns the same `401` message for all authentication failures:

- unknown email
- wrong password
- wrong role
- inactive user

This avoids disclosing which part of the login failed.

### Role-aware authentication
The `role` field is required.

- `role = "startup"` requires `user.is_startup == true`
- `role = "investor"` requires `user.is_investor == true`

### Failed-attempt lockout
Failed login attempts are tracked by email.

After repeated failures, the email is temporarily locked and receives `429 Too Many Requests`.

### Throttling
The endpoint also uses DRF scoped throttling (`login` scope).

---

## Token lifetime policy

Default token lifetimes are controlled by `SIMPLE_JWT` settings.

Current login behavior:

- normal login:
  - access token → default access lifetime
  - refresh token → default refresh lifetime

- login with `remember = true`:
  - access token → **12 hours**
  - refresh token → **30 days**

---

## Example requests

### Startup login

```bash
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{
    "email": "startup@example.com",
    "password": "P@ssw0rd123",
    "role": "startup",
    "remember": true
  }'
```

### Investor login

```bash
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{
    "email": "investor@example.com",
    "password": "P@ssw0rd123",
    "role": "investor"
  }'
```

### Wrong role example

If a user has only startup role and tries to log in as investor:

```json
{
  "email": "user@example.com",
  "password": "P@ssw0rd123",
  "role": "investor"
}
```

Response:

```json
{
  "detail": ["Invalid email or password."]
}
```

---

## Backend implementation notes

Current backend implementation:

- serializer: `scalea/users/serializers.py`
- view: `scalea/users/views.py`
- lockout helpers: `scalea/users/security.py`

The endpoint:

1. reads `email` safely from request payload
2. checks lockout state
3. validates credentials and role
4. clears failure counter on successful login
5. issues JWT access + refresh tokens
6. optionally extends token lifetime when `remember = true`

---

## Testing

Run login tests:

```bash
python manage.py test users.tests.TestLoginApi -v 2
```

If running in Docker:

```bash
docker compose exec backend python manage.py test users.tests.TestLoginApi -v 2
```

---