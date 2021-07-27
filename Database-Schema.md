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
| imgUrl       | string     | not null                  |
| genre        | string     | not null                  |
| artistId     | integer    | not null, foreign key     |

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