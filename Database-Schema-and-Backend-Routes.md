# Database Schema

# Backend Routes
## Users
#### `GET /api/users/`
- Returns information for all users<br>
#### `GET /api/users/:id`
- Returns information for one user

## Sessions
#### `GET /api/auth/`
 Returns the information for the logged in user
#### `POST /api/auth/signup`
- Signs a new user up
#### `POST /api/auth/login`
- Logs in a user
#### `DELETE /api/auth/`
- Logs out a user
