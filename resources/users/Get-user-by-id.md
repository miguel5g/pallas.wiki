## Get user by id `GET /api/users/:id`

This route retrieves a specific user's information by ID. It requires the ID of the user to be passed as a path parameter.

_**Note:** This route requires authentication and admin permission to access._

### Headers

| Name          | Required | description                          |
| ------------- | -------- | ------------------------------------ |
| authorization | No       | A valid JWT token for authentication |

### Success response (200)

```json
{
  "id": "UUID",
  "name": "John",
  "surname": "Doe",
  "permissions": 0,
  "createdAt": "1970-01-01T00:00:00.000Z",
  "updatedAt": "1970-01-01T00:00:00.000Z"
}
```

### Not Found Response (404)

```json
{
  "message": "User not found"
}
```

### Unauthorized response (401)

```json
{
  "message": "Unauthorized"
}
```

### Unauthenticated response (401)

```json
{
  "message": "Invalid token"
}
```
