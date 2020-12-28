## Authentication

* GET /api/auth/login
* GET /api/auth/logout
* POST /api/auth/signup (signup)
* GET /api/auth/unauthorized

## Users

* GET /api/users/id
* PATCH /api/users/id (edit profile)
* GET /api/users (get all users)

## Songs

* GET /api/songs/id 
* PATCH /api/songs/id (need to auth by user for access)
* DELETE /api/songs/id (need to auth by user for access)
* POST /api/songs 
* GET /api/songs (all songs) include db query ?userid=users.id to get songs by user


## Likes
* POST /api/likes 
* DELETE /api/likes/id (need to auth by user for access)
