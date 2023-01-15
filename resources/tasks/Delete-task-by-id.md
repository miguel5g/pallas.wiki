## Delete task `DELETE /api/tasks/:id`

This route allows the user to delete a task with specific id.

_**Note:** This route requires authentication to access._

### Success response (200)

```json
{
  "message": "Task deleted successfully"
}
```

### Unauthenticated response (404)

```json
{
  "message": "Task not found"
}
```

### Unauthenticated response (401)

```json
{
  "message": "Invalid token"
}
```
