# API Routes


## IceCream Reviews

 - A user could see the reviews on the iceCream page
  - `GET /iceCreams/:iceCreamId`
  - `POST /iceCreams/:iceCreamId`
  - `PUT /iceCreams/:reviewId`
  - `DELETE /iceCreams/:reviewId`

## Review Feed (Profile page)

 - A user can see the review feed on another user's profile, as well as his profile info.
  - `GET /users/:userId`
 - A user can add, edit and remove reviews from their review feed.
  - `POST /users/:userId`
  - `DELETE /users/:userId`
  - `DELETE /iceCreams/:reviewId`

## IceCream

 - A user can see a list of iceCreams.
 - A logged in user can add iceCreams to the list and edit or remove ones posted by himself.
  - `GET /iceCreams`
  - `POST /iceCreams`
  - `PUT /iceCreams/:iceCreamId`
  - `DELETE /iceCreams/:iceCreamId`

## Edit ProfilePage
 - A user can add/remove/edit information from his profile page.
  - `PUT /users/:userId/settings`
  - `DELETE /users/:userId/settings`
  


