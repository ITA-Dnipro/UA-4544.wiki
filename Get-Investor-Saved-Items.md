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
- 401 Unauthorized — unauthenticated request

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
