# IceCreams

## Read

- As a user, I can navigate to a page that displays all the currently available ice creams on the website so I can keep up with recent trends.

**Acceptance Criteria:**

- This will be the main page of the website.
- Ice Creams should be displayed separately and link to pages that display their description and review data.

## Create

- As a logged in user, I can submit ice cream creations to be added to the website with their associated vendor.

**Acceptance Criteria:**

- There will be a submissions button on the top of the page below the navigation bar named "Add New Ice Cream".
- The submissions page will feature a form where the user can fill out the ice cream.
- The submit form should indicate what information is necessary.
- Upon successful submission the user will be redirected to the "/" (HomePage) page.
- The user will see their submission update on the HomePage.
- Upon invalid submission the submission form will re-render with error messages
- An invalid submission is defined as not having the required number of characters for each input field.

## Update

- As a logged in user, I can update any of my ice cream submission forms via the HomePage.

**Acceptance Criteria:**

- The IceCream submissions will have an Edit button only available to the author.
- The edit form should indicate what information is necessary.
- Upon successful submission of the users edit they will be redirected to the HomePage.
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as not having the required number of characters for each input field.

## Delete

- As a logged in user, I can delete any of my ice cream submission forms via the HomePage.

**Acceptance Criteria:**

- Users can view their submissions on the HomePage.
- The IceCream submissions will have a Delete button only available to the author.
- Upon successful deletion the ice cream creation will no longer be in the HomePage.

# Ice Cream Reviews

## Create

- As a logged in user, I can submit ice cream reviews to be added to the website.

**Acceptance Criteria:**

- The IceCream page will feature the option to add a review.
- There will be an Add Review button on each individual IceCream page.
- The submit form should indicate what information is necessary.
- Upon successful submission the user will be redirected to the IceCream page.
- The user will see their review update on the ice cream page.
- Upon invalid submission the review form will re-render with error messages.

## Read

- As a logged user, I can view the most recent reviews of a particular IceCream.

**Acceptance Criteria:**

- I can access the reviews of a single IceCream in the individual IceCream page
- IceCream reviews will be displayed at the bottom of the description for the IceCream.

## Update

- As a logged in user, I want to be able to edit a review I've created.

**Acceptance Criteria:**

- There will be an edit button to all the reviews owned by the user.
- The edit form should indicate what information is necessary.
- Upon successful submission of the users edit they will be redirected to the updated review.
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as a not enough characters in the content field.

## Delete

- As a logged in user, I can delete any of my reviews.

**Acceptance Criteria:**

- Users can access a particular review associated to an IceCream by accessing the individual IceCream page.
- The profile page also displays all owned reviews with an associated Delete button.
- Upon successful deletion the review will no longer be in the profile page.

# My Reviews Feed (Review Feed)

### Read

- As a logged user, I can view a list of all my posted reviews to all the different IceCreams.

**Acceptance Criteria:**

- users can access the My Reviews Feed when they click on the My Profile button in the navigation bar.
- The page will display a collection of all the reviews that the user has posted below the user profile information.
- Each item in the list should have the following:
  - picture of IceCream with a link to the page that displays its description and review information.
  - name of the IceCream.
  - description of the IceCream.
  - Delete button for each owned review.

# Profile Page

## Create

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

**Acceptance Criteria:**

- There is a link labeled "Don't have an account? Sign Up Here!" at the bottom /login page that users can access to register for a new account.
- In the `/signup` page, there should be:

  - username field
  - email field
  - password field
  - repeat password field

- There is a Sign Up button to save the information
- Upon successful submission of the users information, they will be redirected to the HomePage ("/").
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as a missing field value.

## Read

- As a logged in user, I would like to be able to read my user profile information.

**Acceptance Criteria:**

- Logged in user should be able to access their profile by clicking the My Profile button in the navigation bar.

- There should be a profile header that displays the user's:
  - username
  - email

- There will be a reviews feed with all the owned reviews of the user.

## Update

- As a logged in user, I would like to edit my profile information so that I can keep my account up to date.

**Acceptance Criteria:**

- In the Profile Page, below the profile information, an Edit button will exist for users to update their data.
- Upon being redirected to the account setting page they can update their:
  - username
  - email
- There should be an Accept button to save the change, and a cancel button to discard the change.
- Upon successful submission of the users edit they will be redirected to the `/profile` page with the updated information.
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as a missing field value or not enough characters in the required inputs.

## Delete (BONUS) (WORK IN PROGRESS)

- As a logged in user, I would like to be able to change my account status to inactive so that I can take a break from Scooped.

**Acceptance Criteria:**

- There should be a button to deactivate their own account in the account setting page, will pop up a message to confirm deactivation of the account
- Once the 'Confirm' button is clicked, the account status should change to inactive and the user should be logged out and redirected to the home page(`/`) as an anonymous user.
- The deactivated user's profile and reviews won't be found in the app.
- If the inactivated user try to log back in, a message will pop up to confirm re-activation of the account.

# Shops

## Read

- As a logged user, I can navigate to a page that displays all the currently available ice creams shops on the website.

**Acceptance Criteria:**

- In the HomePage there will be a Shops button on the upper left corner of the screen that links to a page displaying a collection of shops.
- Users can access a particular shop by clicking on the Shop card container of their choice.
- Individual Shop page will display the direction of the shop's location as well as all the ice creams associated to that shop.

# Friendships (BONUS) (WORK IN PROGRESS)

## Read

- As a user, I can see all my friends (and other user's friends?).

**Acceptance Criteria:**

- This will be accessed through the profile page.
- Friends should be displayed separately and link to pages that display their profiles.

## Create

- As a logged in user, I can send other users friend requests.

**Acceptance Criteria:**

- There will be an "add friend" button on the profile page of other users.
- The requested user must accept the friendship request.
- Upon acceptance of the request, the two users will become friends.
- Upon rejection of the request, the user who issued the request will be notified(?).


## Delete

- As a logged in user, I can delete any of my friends via a "remove friend" button on friend's profile pages.

**Acceptance Criteria:**

- There will be a "remove friend" button on the top where the user can remove a friend.
- The user's friends profile pages have a "remove friend" button at the top.
- Upon successful deletion the two users will no longer be friends.
- Inactive user's profile & reviews shouldn't be available (filter it with a middleware function that checks user's "isActive" status)

