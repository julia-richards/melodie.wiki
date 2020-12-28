## Users

* GET /api/users/id
* PATCH /api/users/id (edit profile)
* POST /api/users (signup)
* GET /api/users (get all users)

## Songs

* GET /api/songs/id 
* PATCH /api/songs/id (need to auth by user for access)
* DELETE /api/songs/id (need to auth by user for access)
* POST /api/songs 
* GET /api/songs (all songs) include db query ?userid=users.id to get songs by user
* GET /api/users/id/songs/id (song page)


## Likes
* POST /api/likes 
* DELETE /api/likes/id (need to auth by user for access)

## Search
* GET /api/search query ? by text in user or song