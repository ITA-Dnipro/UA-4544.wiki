# `POST` `/api/auth/register/`

This endpoint handles registration for both **Startups** and **Investors**. The system dynamically creates the appropriate profile based on the `role` field and initiates the email verification process.

**URL:** `/api/auth/register/`  
**Method:** `POST`  
**Access:** Public  


## Request Body (JSON)

### Required Fields
| Field | Type | Description |
| :--- | :--- | :--- |
| `email` | `string` | User email (normalized automatically). |
| `password` | `string` | Minimum 8 characters. Validated server-side. |
| `role` | `string` | Must be either **`startup`** or **`investor`**. |

### Profile-Specific Fields
The following fields are mapped from the request to the respective profile models:

| Request Key | Model Attribute | Profile Role | Description |
| :--- | :--- | :--- | :--- |
| `company_name` | `company_name` | Both | Official name of the entity. |
| `website` | `website` | Both | Corporate or professional URL. |
| **`short_pitch`** | **`description`** | **Startup** | Brief pitch (mapped to `description` field). |
| `bio` | `bio` | Investor | Professional background. |
| `investment_focus`| `investment_focus` | Investor | Industries or stages of interest. |


## Logic & Security Policies

* **Account Activation:** New users are created with `is_active=False`. Access to the system is restricted until the email address is verified.
* **Email Verification:** Upon a successful `POST` request, the system generates a unique token and sends a verification link to the user's email.
* **Anti-Enumeration Strategy:** To protect user privacy, the API returns a `201 Created` status even if the email is already registered. This prevents malicious actors from identifying existing accounts.
* **Code Quality:** All backend logic is strictly linted and formatted using **Ruff** to ensure high standards.

## Example Request
`POST` `/api/auth/register/`

#### Body (Startup):
```json
{
  "email": "founder@startup.io",
  "password": "SecurePassword123!",
  "role": "startup",
  "company_name": "TechFlow AI",
  "short_pitch": "Automating workflows with neural networks.",
  "website": "https://techflow.io"
}
```
#### Body (Investor):
```json
{
  "email": "investor@example.com",
  "password": "StrongPassword123!",
  "role": "investor",
  "bio": "Experienced angel investor.",
  "investment_focus": "SaaS",
}
```

## Responses 
#### 201 Created
Returned on successful registration OR if the email already exists (Security Policy)
```json
{
  "email": "founder@startup.io",
  "detail": "Verification email sent. Please check your inbox."
}
```
### Error Responses
#### 400 Bad Request
Returned if validation fails (e.g., weak password or malformed email).
```json
{
  "error": "validation_error",
  "details": {
    "password": [
      "Ensure this field has at least 8 characters."
    ],
    "email": [
      "Enter a valid email address."
    ]
  }
}
```