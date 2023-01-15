## Sign out `DELETE /api/auth`

This route allows the user to log out of their account by invalidating the current session token.

_**Note:** This route requires authentication to access._

### Success response (200)

```json
{
  "message": "Session deleted successfully"
}
```

### Unauthenticated response (401)

```json
{
  "message": "Invalid token"
}
```
