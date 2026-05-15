# GET /api/users/{user_id}/saved/

## Description

This endpoint returns a paginated list of the investor's saved startups and projects as cards. Accessible only to the profile owner or a superuser.

---

## URL

```
GET /api/users/{user_id}/saved/
```

- `{user_id}` — The user (investor) ID whose saved items are being requested.

---

## Query Parameters

- `type` (optional):
  - `startup` — return only startups
  - `project` — return only projects
- `page` (optional): page number (pagination)
- `page_size` (optional): number of items per page (default: 12)

---

## Response (200 OK)

The response is a paginated list of saved item cards:

```
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 17,
      "type": "project",
      "title": "AI Platform",
      "slug": "ai-platform",
      "thumbnail_url": "https://.../logo.png",
      "short_description": "AI for business",
      "tags": ["ai", "b2b"],
      "saved_at": "2026-05-14T12:34:56Z",
      "is_available": true,
      "unavailable_reason": null
    },
    {
      "id": 18,
      "type": "project",
      "title": "Unavailable project",
      "slug": null,
      "thumbnail_url": null,
      "short_description": null,
      "tags": [],
      "saved_at": "2026-05-14T12:35:00Z",
      "is_available": false,
      "unavailable_reason": "This project is private."
    },
  ]
}
```

---

## Response Codes

- 200 OK — success, returns the list
- 403 Forbidden — only accessible to the owner or superuser

---

## Examples

### Request only projects:
```
GET /api/users/42/saved/?type=project
```

### Request second page with 5 items per page:
```
GET /api/users/42/saved/?page=2&page_size=5
```

---

## Notes
- For unavailable projects (e.g., private/unlisted), only minimal info and the reason for unavailability are returned.
# `POST` `/api/users/{user_id}/saved/` 
# `DELETE` `/api/users/{user_id}/saved/{saved_id}/`

## Overview

These endpoints allow investors to add and remove items from their personal saved list.

Supported item types:
- `startup` — maps to `StartupProfile`
- `company` — also maps to `StartupProfile`
- `project` — maps to `Project`

---

## POST — Save an item

**URL:** `/api/users/{user_id}/saved/`  
**Method:** `POST`  
**Access:** Authenticated investors only

### URL parameters

| Parameter | Type | Description |
|---|---|---|
| `user_id` | integer | The investor's user ID |

### Request body

```json
{
  "target_type": "startup",
  "target_id": "1"
}
```

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `target_type` | string | yes | Type of item: `startup`, `company`, or `project` |
| `target_id` | string | yes | ID of the item to save (string to support UUID for projects) |

### Success responses

#### `201 Created` — item was saved

```json
{
  "saved_id": 1,
  "saved_at": "2026-05-08T13:06:22.752546Z"
}
```

#### `200 OK` — item was already saved (idempotent)

Returns the same `saved_id` and `saved_at` as when the item was first saved. Duplicate saves do not create new records.

### Response fields

| Field | Type | Description |
|---|---|---|
| `saved_id` | integer | ID of the `SavedItem` record — use this to delete |
| `saved_at` | string | Timestamp when the item was first saved |

### Error responses

| Code | Description |
|---|---|
| `400 Bad Request` | Invalid `target_type` or `target_id` too long |
| `401 Unauthorized` | Not authenticated |
| `403 Forbidden` | User is not an investor, or is accessing another user's list |
| `404 Not Found` | Target item does not exist |

---

## DELETE — Remove a saved item

**URL:** `/api/users/{user_id}/saved/{saved_id}/`  
**Method:** `DELETE`  
**Access:** Authenticated investors only

### URL parameters

| Parameter | Type | Description |
|---|---|---|
| `user_id` | integer | The investor's user ID |
| `saved_id` | integer | The `SavedItem` record ID returned by POST |

### Success response

#### `204 No Content`

Empty response body.

### Error responses

| Code | Description |
|---|---|
| `401 Unauthorized` | Not authenticated |
| `403 Forbidden` | Not an investor, or accessing another user's list |
| `404 Not Found` | `saved_id` not found or belongs to another investor |

---

## Security behavior

- Only investors (`is_investor = true`) can access these endpoints
- A user can only manage **their own** saved list — accessing another user's `user_id` returns `403`
- Target existence is validated before saving — non-existent `target_id` returns `404`

---

## Example requests

### Save a startup

```bash
curl -X POST http://localhost:8000/api/users/3/saved/ \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "target_type": "startup",
    "target_id": "1"
  }'
```

### Remove a saved item

```bash
curl -X DELETE http://localhost:8000/api/users/3/saved/1/ \
  -H "Authorization: Bearer <access_token>"
```

---

## Backend implementation notes

- serializer: `scalea/investors/serializers.py`
- view: `scalea/investors/views.py`
- model: `SavedItem` in `scalea/investors/models.py`
- URL routing: `scalea/investors/urls.py` included under `api/users/`

The endpoint:

1. Checks that requester is an investor
2. Validates ownership (`request.user.id == user_id`)
3. Validates `target_type` and `target_id` via serializer
4. Checks that target object exists in DB
5. Uses `get_or_create` for idempotent saves

---

## Testing

```bash
python manage.py test investors -v 2
```

If running in Docker:

```bash
docker compose exec backend python manage.py test investors -v 2
```
