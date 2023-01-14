## Create user `POST /api/users`

This route allows the creation of new users in the system. It requires a valid request body containing the user's information.

### Request body

- name (string, min 3 characters, max 16 characters): User's first name
- surname (string, min 3 characters, max 16 characters): User's last name
- email (string, email format): User's email address
- password (string, min 6 characters, max 24 characters): User's password

### Success response (201)

```json
{
  "message": "User successfully created"
}
```

### Invalid request body (400)

```json
{
  "message": "Invalid request body",
  "errors": [
    {
      "code": "too_small",
      "message": "The minimum length of the \"surname\" field is 6 characters"
    },
    {
      "code": "invalid_type",
      "message": "The \"password\" field must be a string"
    }
  ]
}
```

### Email already exists (400)

```json
{
  "message": "Email already exists"
}
```
