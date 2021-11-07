## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| email | varchar(255) | not null, unique |
| username | varchar(100) |not null, unique   |
| hashed_password | varchar(255) | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |



## `albums`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| songId | int  | not null, unique |
| artistId | int  |not null, unique   |
| reviewId | int  | not null |
| title | varchar(255) | not null |
| genre | varchar(255) | not null |
| imageURL | varchar(255) | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## `songs`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| name | varchar(255)  | not null, unique |
| duration | int  |not null, unique   |
| albumId| int | not null |
| artistId | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## `playlists`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| userId | int  | not null, unique |
| name | varchar(255)  |not null, unique   |
| imageURL| varchar | not null |
| description | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |



## `songs_playlists`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| songId | int  | not null, unique |
| playlistId | varchar(255)  |not null, unique   |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## `artists`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| name | varchar(255)  | not null, unique |
| bio | varchar(255)  |not null, unique   |
| profileURL| varchar | not null |
| headerURL | varchar | not null |
| biopictureURL | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## `reviews`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| albumId | int | not null, unique |
| description | varchar(255)  |not null, unique   |
| rating| int | not null |
| userId | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |





