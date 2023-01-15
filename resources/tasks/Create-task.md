## Create task `POST /api/tasks`

This route allows the creation of new task in the system. It requires a valid request body containing the task's information.

_**Note:** This route requires authentication to access._

### Request body

- title (string, min 3 characters, max 128 characters): Task's title

### Success response (201)

```json
{
  "message": "Task successfully created"
}
```

### Invalid request body (400)

```json
{
  "message": "Invalid request body",
  "errors": [
    {
      "code": "too_small",
      "message": "The minimum length of the \"title\" field is 3 characters"
    }
  ]
}
```

### Unauthenticated response (401)

```json
{
  "message": "Invalid token"
}
```
