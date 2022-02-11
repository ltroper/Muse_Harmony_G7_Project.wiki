# User-facing routes

## `/login`

### log in page

This page displays a log in form
 - `GET /login`
 - `POST /login`

## `/signup`

### sign up page

This page displays a signup form
 - `GET /signup`
 - `POST /signup`

## `/`

This page displays the ten most recent reviewed songs as well as a navigation bar with login/signup buttons. Logged in users can like a song.

 - `GET /`
 - `POST /songs/:songId/likes`
 - `DELETE /songs/:songId/likes`

## `/songs`

This page displays the list of songs available for me as well as the ability to add/remove my own like and if I listened to or want to listen to a specific song. 
 - `GET /`
 - `POST /songs/:songId/likes`
 - `DELETE /songs/:songId/likes`
 - `POST /playlist/:playlistId`
 - `DELETE /playlist/:playlistId`

## `/songs/:songId`

This page displays a song with listed reviews as well as the functionality to add reviews, likes, or to custom playlists.
 - `GET /`
 - `POST /songs/:songId/likes`
 - `DELETE /songs/:songId/likes`
 - `POST /playlist/:playlistId`
 - `DELETE /playlist/:playlistId`
 - `POST /reviews/:reviewId`
 - `PUT /reviews/:reviewId`
 - `DELETE /reviews/:reviewId`

## `/users/:Id` (logged in user profile)

This page displays the songs I have recently liked, songs that I want to listen to, and my custom playlists.
 - `GET /`
 - `POST /songs/:songId/likes`
 - `DELETE /songs/:songId/likes`
 - `CREATE /playlist/:playlistId`
 - `PUT /playlist/:playlistId`
 - `DELETE /playlist/:playlistId`

## `/users/:Id` (other user profile)

This page displays the songs they have recently liked and their custom playlists.
 - `GET /`
 - `POST /songs/:songId/likes`
 - `DELETE /songs/:songId/likes`

