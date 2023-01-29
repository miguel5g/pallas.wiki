## Get task by id `GET /api/tasks/:id`

This route retrieves the task data associated with a specific task ID. The endpoint accepts the task ID as a parameter and returns the details of the task.

_**Note:** This route requires authentication to access_

### Success response (200)

```json
{
  "id": "UUID",
  "title": "Hello World",
  "status": "TODO", // can also be "DOING" or "DONE"
  "createdAt": "1970-01-01T00:00:00.000Z",
  "updatedAt": "1970-01-01T00:00:00.000Z"
}
```

### Unauthorized response (401)

```json
{
  "message": "Invalid token"
}
```

### Not found response (404)

```json
{
  "message": "Task not found"
}
```
