# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User
  * `POST /api/auth/login` - login
  * `POST /api/auth/logout` - logout
  * `POST /api/auth/signup` - signup
 
## Songs
  * `GET /api/songs/:id` - shows relevant data for album/review/playlist/artist page and music player

## Albums
  * `GET /api/albums/:id` - shows relevant data for album page
  * `GET /api/albums/:id/reviews` - shows relevant data for reviews for an album
  * `POST /api/albums/:id/add_review` - create a review

## Artists
  * `GET /api/artist/:id` - shows relevant data for album page

## Playlists 
  * `GET /api/playlist_routes` - shows relevant data for playlists of that user on side bar
  * `GET /api/playlist_routes/:id` - shows relevant data for a specific playlist
  * `POST /api/playlist_routes/add` - create a playlist
  * `POST /api/playlist_routes/:id/edit` - edit a playlist
  * `DELETE /api/playlist_routes/:id/delete` - delete a playlist
  * `GET /api/playlist_routes/:id/songs` - shows relevant songs for a specific playlist
  * `POST /api/playlist_routes/songs/add` - add songs to a playlist





