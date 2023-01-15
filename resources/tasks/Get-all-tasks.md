## Get all tasks `GET /api/tasks`

This route retrieves a list of all user tasks on the system and returns them.

_**Note:** This route requires authentication to access_

### Success response (200)

```json
{
  "tasks": [
    {
      "id": "UUID",
      "title": "Hello World",
      "status": "TODO", // can also be "DOING" or "DONE"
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
