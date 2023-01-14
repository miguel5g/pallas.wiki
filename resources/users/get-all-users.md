## Get all users `GET /api/users`

This route retrieves a paginated list of all users in the system and returns their public data.

_**Note:** This route requires authentication and admin permission to access_

### Headers

| Name          | Required | description                          |
| ------------- | -------- | ------------------------------------ |
| authorization | No       | A valid JWT token for authentication |

### Query parameters

| Name | Type   | Required | default | description                            |
| ---- | ------ | -------- | ------- | -------------------------------------- |
| page | number | No       | 1       | The current page number for pagination |

### Success response (200)

```json
{
  "page": 1,
  "totalUsers": 2,
  "totalPages": 1,
  "perPage": 20,
  "users": [
    {
      "id": "UUID",
      "name": "John",
      "surname": "Doe",
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z"
    },
    {
      "id": "UUID",
      "name": "Jane",
      "surname": "Doe",
      "createdAt": "1970-01-01T00:00:00.000Z",
      "updatedAt": "1970-01-01T00:00:00.000Z"
    }
  ]
}
```

### Unauthorized response (401)

```json
{
  "message": "Invalid token"
}
```
