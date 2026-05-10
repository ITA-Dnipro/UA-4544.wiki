# `GET /api/profiles/{id}/`
# `PUT/PATCH ## /api/profiles/{id}/`

The Unified Profile API provides a single, "smart" endpoint for managing both Startup and Investor profiles.
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET`|`/api/profiles/{id}/`|Public*|Retrieve public profile data|
|`PUT`|`/api/profiles/{id}/`|Owner/Admin|Full profile replacement|
|`PATCH`|`/api/profiles/{id}/`|Owner/Admin|Partial profile update|

#### *Visibility Logic: If a Startup profile is not yet published (is_published=False), a GET request will return a 404 Not Found unless the requester is the Owner or an Admin.

## Authentication
All write operations (PUT, PATCH) require a Bearer Token in the request header.

Header Format:

```json
{
  "Authorization": "Bearer {{token}}"
}
```
## Example Requests & Responses
### Retrieve Startup Profile (GET)

Request: `GET /api/profiles/42/`

Success Response `(200 OK):`

```json
{
    "id": 42,
    "type": "startup",
    "company_name": "Tech Dynamics",
    "short_description": "AI platform",
    "about_html": "<p>Revolutionary AI platform.</p>",
    "website": "https://techdynamic.test",
    "followers_count": 15,
    "projects_count": 2,
    "is_published": true
}
```
### Partial Update Startup (PATCH)

Request: `PATCH /api/profiles/42/`

```json
{
    "short_description": "Updated tagline via API",
    "tags": ["ai", "saas"]
}
```
Success Response `(200 OK):`
The API returns the full updated public payload.

### Full Update Investor (PUT)

Request: `PUT /api/profiles/10/`

```json
{
    "investor_name": "Jane Doe",
    "bio": "Experienced angel investor.",
    "website": "https://janedoe.invest",
    "investment_focus": ["Fintech", "Green Energy"]
}
```
## Error Responses
### `400 Bad Request` (Validation Error)
Occurs when URL formats are invalid or required fields are missing.

```json
{
    "website": ["Enter a valid URL."],
    "company_name": ["This field is required."]
}
```
### `401 Unauthorized`
Occurs when the Authorization header is missing, malformed, or the token is expired.

```json
{
    "detail": "Authentication credentials were not provided."
}
```
### `403 Forbidden` (Permission Error)
Occurs when attempting to edit a profile you do not own.
```json
{
    "detail": "You do not have permission to perform this action."
}
```
### `404 Not Found`
Occurs if the ID does not exist, or if the profile is an unpublished Startup draft and you are not the owner.
```json
{
    "detail": "Not found."
}
```
## Supported Parsers

The view supports three parsing formats for flexibility:

- JSONParser (Standard API calls)

- MultiPartParser (File/Image uploads)

- FormParser (Standard HTML forms)