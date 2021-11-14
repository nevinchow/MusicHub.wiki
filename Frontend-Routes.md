# User-facing routes

## `/`
This is the home page for logged out users. This displays site details and relevant links highlighting the features of the website. This log-in and signup buttons will be readily available.
### Landing page
* `GET /`



## `/login`
This page displays a log in form
### Login page
* `GET /login`
* `POST /login`



## `/sign-up`
This page displays a signup form.
### Signup page
* `GET /sign-up`
* `POST /sign-up`



## `/main`
This route leads to the main page users are redirected to upon logging in. 
### Main page
* `GET /main


## `/artist`
This route leads to the artists page.
### Artist page
* `GET /artist/:artistId` 

## `/album`
This route leads to a specific album page.
### Album page
* `GET /album/:albumId` 

## `/search`
### Search bar

## `/albums/:albumId/reviews`
### Album reviews page

## `/playlists`
### Playlist
* `POST /playlists/add` 
* `POST /playlists/:id/edit` 
* `GET /playlists/:id` 




