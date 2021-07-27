# Database Schema

## `users`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| userName     | string     | not null, unique          |
| email        | string     | not null, unique          |
| imgUrl       | string     | not null                  |
| hashPassword | string     | not null                  |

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
#### `GET /api/library/:id`
- Returns information for one library

## Playlists
#### `GET /api/playlists/:id`
- Returns information for one playlist

#### `POST /api/playlists/`
- Creates a new playlist

#### `PUT /api/playlists/:id`
- Edits one playlist

#### `DELETE /api/playlists/:id`
- Deletes a playlist

## Artists
#### `GET /api/artists/`
- Returns information for all artists

#### `GET /api/artists/:id`
- Returns information for one artist

## Albums
#### `GET /api/albums/`
- Returns information for all albums

#### `GET /api/albums/:id`
- Returns information for one album

## Songs
#### `GET /api/songs/`
- Returns information for all songs