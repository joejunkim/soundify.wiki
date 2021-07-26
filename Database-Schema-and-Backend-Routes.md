# Database Schema

# Backend Routes
## Users
#### `GET /api/users/`
- Returns information for all users
#### `GET /api/users/:id`
- Returns information for one user

## Sessions
#### `GET /api/auth/`
- Returns the information for the logged in user
#### `POST /api/auth/signup`
- Signs a new user up
#### `POST /api/auth/login`
- Logs in a user
#### `DELETE /api/auth/`
- Logs out a user

## Libraries
#### `GET /api/library/playlists`
- Returns information for the logged in user's playlists
#### `GET /api/library/tracks`
- Returns information for the logged in user's liked songs

## Playlists
#### `GET /api/playlists/:id`
- Returns information for the one playlist

#### `POST /api/playlists/`
- Creates a new playlist

#### `PUT /api/playlists/:id`
- Edits one playlist

#### `DELETE /api/playlists/:id`
- Deletes a playlist

## Artists
#### `GET /api/artists/:id`
- Returns information for the one artist

## Albums
#### `GET /api/albums/:id`
- Returns information for the one album