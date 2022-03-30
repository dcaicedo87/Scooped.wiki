## Landing Page
`/`
- This page displays all the currently available ice creams
- All users can see and click on login/signup button from this page

## Signup Page
`/signup`
- An unregistered user can create an account 
- A registered user can click on 'login' link to go to login page


## Login Page
`/login`
- A registered user can log in to their account
- An unregistered user can click on 'signup' link to go to signup page

## Profile Page
`/users/:userId`

- A logged-in user can see their/other user's account information (in profile header) and their review list (in profile body)
- The edit button (to edit their account info) will be displayed if the user is on their own profile page

**Navbar(header)**
- A user can see the navigation bar and sidebar to navigate from any pages
- The navbar has the logged-in user's pfp with a dropdown that has a link of the user's profile page and a logout button

## Account Setting Page
`/users/:userId/settings`
- 