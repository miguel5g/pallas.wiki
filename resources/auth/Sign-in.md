## Sign in `POST /api/auth`

This route handles user sign-in. It accepts user credentials and returns a token on successful login.

### Query parameters

| Name | Type                            | Required | default    | description                                                                                                                                                           |
| ---- | ------------------------------- | -------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| mode | `'authorization'` or `'cookie'` | No       | `'cookie'` | The application returns an authentication token in the response body if the `mode` parameter is set to `'authorization'`, otherwise it returns the token in a cookie. |

### Request body

- email (string, email format): User's email address
- password (string, min 6 characters, max 24 characters): User's password

### Success response (201)

```json
{
  "message": "Successfully authenticated"
}
```

### Invalid request body (400)

```json
{
  "message": "Invalid request body",
  "errors": [
    {
      "code": "invalid_type",
      "message": "The \"email\" field must be a string"
    },
    {
      "code": "invalid_type",
      "message": "The \"password\" field must be a string"
    }
  ]
}
```

### User not found (404)

```json
{
  "message": "User not found"
}
```
