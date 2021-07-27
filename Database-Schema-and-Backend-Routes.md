# Database Schema

## `users`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| userName     | string     | not null, unique          |
| email        | string     | not null, unique          |
| imgUrl       | string     | not null                  |
| hashPassword | string     | not null                  |

## `artists`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| name         | string     | not null, unique          |
| imgUrl       | string     | not null                  |
| description  | string     | not null                  |
| genre        | string     | not null                  |

## `albums`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| title        | string     | not null                  |
| artistId     | integer    | not null, foreign key     |
| imgUrl       | string     | not null                  |
| genre        | string     | not null                  |

## `songs`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| title        | string     | not null                  |
| albumId      | integer    | not null, foreign key     |

## `libraries`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| userId       | integer    | not null, foreign key     |

## `playlists`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| title        | string     | not null                  |
| imgUrl       | string     | not null                  |
| description  | string     | not null                  |

## `songs_playlists`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| songId       | integer    | not null, foreign key     |
| playlistId   | integer    | not null, foreign key     |

## `songs_libraries`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| songId       | integer    | not null, foreign key     |
| libraryId    | integer    | not null, foreign key     |

## `bonus__libraries_playlists`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| playlistId   | integer    | not null, foreign key     |
| libraryId    | integer    | not null, foreign key     |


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