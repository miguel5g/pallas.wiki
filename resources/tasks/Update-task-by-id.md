## Update task `PATCH /api/tasks/:id`

This route allows the update of a task in the system. It requires a valid request body containing the task's updated information.

_**Note:** This route requires authentication to access._

### Request body

- title (string, min 3 characters, max 128 characters): Task's title
- status (string, one of `['TODO', 'DOING', 'DONE']`): Task's progress status

### Success response (201)

```json
{
  "message": "Task successfully updated"
}
```

### Invalid task status (422)

```json
{
  "message": "Invalid task status"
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

### Task not found (404)

```json
{
  "message": "Task not found"
}
```
