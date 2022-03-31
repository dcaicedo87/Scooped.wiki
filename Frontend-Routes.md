## Landing Page
`/iceCreams`
- This page displays the top rated iceCreams in the user's area.
- All users can see and click on login/signup button from this page

## Shops Page
`/shops`
- This page displays the top rated shops in the user's area.
- All users can see and click on login/signup button from this page

**Navbar(header)**
- A user can see the navigation bar to navigate to other pages
- FOR ALL USERS: The navbar displays the logo with a link to homepage(`/`), and a searchbar.
- FOR LOGGED-IN USERS: The navbar displays a nav link to profile-page(/:userId), logout button.
- FOR NON-LOGGED-IN USERS: The navbar displays login & signup buttons 

## Signup Page
`/signup`
- An unregistered user can create an account 


## Login Page
`/login`
- A registered user can log in to their account

## Profile Page
`/users/:userId`

- A logged-in user can see their/other user's account information (in profile header) and their review feed (in profile body)
- The edit button (to edit their account info) will be displayed if the user is on their own profile page
- List of friends is displayed


## Account Setting Page
`/users/:userId/settings`
- A logged-in user can edit their account information in this page
- If the user clicked on the save button, it will update the data and redirect to their profile page (`/users/:userId`)
- If the user clicked on the "Deactivate" button, a message to confirm the deactivation will pop up(using "alert")
  - if the user clicked on the "confirm" button, it will deactivate their account, log them out, and redirect to the landing page(`/`)


## IceCream Page
`/iceCream/:iceCreamId`
- Any user can see the specific iceCream information, reviews by other users, a share button, and a link to the iceCream shop.
- Logged in users can check-in to post a review.
- Logged in users can delete/edit their own reviews.

## Shop page
`/shops/:shopId`
- Any user can see the shop's information, top iceCream reviews, a share button, the list of iceCream flavors of that shop.
