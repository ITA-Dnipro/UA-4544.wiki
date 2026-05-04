# `POST` `/api/auth/refresh/` and `POST` `/api/auth/logout/`

These endpoints implement JWT session lifecycle management:
- refreshing access tokens via a valid refresh token,
- revoking refresh tokens on logout.

**Base URL:** `/api/auth/`  
**Access:** Public (`AllowAny`) with token-based validation and throttling.

---

## 1) Refresh Access Token

### Endpoint
**URL:** `/api/auth/refresh/`  
**Method:** `POST`

### Request Body (JSON)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `refresh` | `string` | Yes | Valid JWT refresh token. |

### Example Request

```json
{
  "refresh": "<jwt-refresh-token>"
}
```

### Success Response

#### `200 OK`
```json
{
  "access": "<jwt-access-token>"
}
```

### Error Response

#### `401 Unauthorized`
Returned when refresh token is invalid, expired.

```json
{
  "detail": "Token is invalid",
  "code": "token_not_valid"
}
```

#### `401 Unauthorized`
Returned when refresh token is blacklisted.

```json
{
  "detail": "Token is blacklisted",
  "code": "token_not_valid"
}
```
---

## 2) Logout (Revoke Refresh Token)

### Endpoint
**URL:** `/api/auth/logout/`  
**Method:** `POST`

### Request Body (JSON)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `refresh` | `string` | Yes | Refresh token to revoke (blacklist). |

### Example Request

```json
{
  "refresh": "<jwt-refresh-token>"
}
```

### Success Response

#### `204 No Content`
No response body.

### Error Responses

#### `400 Bad Request`
Returned if `refresh` is missing or token cannot be blacklisted (invalid/expired).

```json
{
  "refresh": [
    "This field may not be blank."
  ]
}
```

or

```json
{
  "detail": "Invalid or expired token."
}
```

---

## Security & Session Policies

### Token TTL Policy
Configured in `SIMPLE_JWT`:

- **Access token lifetime:** `15 minutes`
- **Refresh token lifetime:** `7 days`

### Throttling
The endpoint also uses DRF scoped throttling.

### Revocation Policy
- On logout, submitted refresh token is added to SimpleJWT blacklist.
- Blacklisted refresh token cannot be used for `/api/auth/refresh/`.

### Password Reset Session Invalidation
After successful password reset confirmation, all active refresh tokens for that user are blacklisted (existing sessions are invalidated).

