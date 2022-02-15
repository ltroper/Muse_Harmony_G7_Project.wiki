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
 - `POST /albums/:albumId/likes`
 - `DELETE /albums/:albumId/likes`

## `/albums`

This page displays the list of albums available for me as well as the ability to add/remove my own like and if I listened to or want to listen to a specific album. 
 - `GET /`
 - `POST /albums/:albumId/likes`
 - `DELETE /albums/:albumId/likes`
 - `POST /library/:libraryId`
 - `DELETE /library/:libraryId`

## `/albums/:albumId`

This page displays an album with listed reviews as well as the functionality to add reviews, likes, or to custom playlists.
 - `GET /`
 - `POST /albums/:albumId/likes`
 - `DELETE /albums/:albumId/likes`
 - `POST /library/:libraryId`
 - `DELETE /library/:libraryId`
 - `POST /reviews/:reviewId`
 - `PUT /reviews/:reviewId`
 - `DELETE /reviews/:reviewId`

## `/users/:Id` (logged in user profile)

This page displays the albums I have recently liked, albums that I want to listen to, and my custom playlists.
 - `GET /`
 - `POST /albums/:albumId/likes`
 - `DELETE /albums/:albumId/likes`
 - `CREATE /library/:libraryId`
 - `PUT /library/:libraryId`
 - `DELETE /library/:libraryId`

## `/users/:Id` (other user profile)

This page displays the songs they have recently liked and their custom playlists.
 - `GET /`
 - `POST /albums/:albumId/likes`
 - `DELETE /albums/:albumId/likes`

