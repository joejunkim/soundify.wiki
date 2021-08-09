## `users`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| userName     | string     | not null, unique          |
| email        | string     | not null, unique          |
| hashPassword | string     | not null                  |

## `artists`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| name         | string     | not null, unique          |
| imgUrl       | string     | not null                  |
| description  | string     |                           |

## `albums`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| name         | string     | not null                  |
| imgUrl       | string     |                           |
| year         | integer    | not null                  |
| artistId     | integer    | not null, foreign key     |

## `songs`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| name         | string     | not null                  |
| source       | string     | not null                  |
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
| name         | string     | not null                  |
| image        | string     |                           |
| description  | string     |                           |
| libraryId    | integer    | not null, foreign key     |

## `songsToPlaylists`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| songId       | integer    | not null, foreign key     |
| playlistId   | integer    | not null, foreign key     |

## `songsToLibraries`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| songId       | integer    | not null, foreign key     |
| libraryId    | integer    | not null, foreign key     |

## `artistsToLibraries`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| artistId     | integer    | not null, foreign key     |
| libraryId    | integer    | not null, foreign key     |

## `albumsToLibraries`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| albumId      | integer    | not null, foreign key     |
| libraryId    | integer    | not null, foreign key     |

## `bonus__libraries_playlists`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| playlistId   | integer    | not null, foreign key     |
| libraryId    | integer    | not null, foreign key     |