# Backend Routes
## Users
#### `POST /api/users/`
- Signs a new user up

## Sessions
#### `GET /api/auth/`
- Restore session user
#### `POST /api/auth/`
- Log in existing user
#### `DELETE /api/auth/`
- Log out session user

## Libraries
#### `GET /api/libraries/`
- Returns information for all libraries
#### `POST /api/libraries/`
- Creates a new library when new user signs in

## Playlists
#### `GET /api/playlists/`
- Returns information for all playlists

#### `POST /api/playlists/`
- Creates a new playlist

#### `PUT /api/playlists/:id`
- Edits one playlist

#### `DELETE /api/playlists/:id`
- Deletes a playlist

## Artists
#### `GET /api/artists/`
- Returns information for all artists

## Albums
#### `GET /api/albums/`
- Returns information for all albums

## Songs
#### `GET /api/songs/`
- Returns information for all songs

## Songs To Libraries
#### `GET /api/songstolibraries/`
- Returns information for all songs already in a library
#### `POST /api/songstolibraries/`
- Adds a song to a single library
#### `DELETE /api/songstolibraries/`
- Deletes a song from a single library

## Songs To Playlists
#### `GET /api/songstoplaylists/`
- Returns information for all songs already in a playlist
#### `POST /api/songstoplaylists/`
- Adds a song to a single playlist
#### `DELETE /api/songstoplaylists/`
- Deletes a song from a single playlist

## Artists To Libraries
#### `GET /api/artiststolibraries/`
- Returns information for all artists already in a library
#### `POST /api/artiststolibraries/`
- Adds an artist to a single library
#### `DELETE /api/artiststolibraries/`
- Deletes an artist from a single library

## Albums To Libraries
#### `GET /api/albumstolibraries/`
- Returns information for all albums already in a library
#### `POST /api/albumstolibraries/`
- Adds an album to a single library
#### `DELETE /api/albumstolibraries/`
- Deletes an album from a single library