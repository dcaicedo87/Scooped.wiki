# Ice Creams

## Read

- As a user, I can navigate to a page that displays all the currently available ice creams on the website so I can keep up with recent trends.

**Acceptance Criteria:**

- This will be the main page of the website.
- Ice Creams should be displayed separately and link to pages that display their description and review data.

## Create

- As a logged in user, I can submit ice cream creations to be added to the website with their associated vendor.

**Acceptance Criteria:**

- There will be a submissions button on the navigation bar only available to logged in users named "Add New Ice Cream".
- The submissions page will feature a form where the user can fill out the ice cream and vendor information.
- The submit form should indicate what information is necessary.
- Upon successful submission the user will be redirected to the /submissions page.
- The user will see their submission update on the submissions page.
- Upon invalid submission the submission form will re-render with error messages
- An invalid submission is defined as a missing ice cream or vendor value.

## Update

- As a logged in user, I can update any of my ice cream submission forms via the /submissions page.

**Acceptance Criteria:**

- There will be an update submission button on your submissions page allowing logged in users to update previous ice cream submissions.
- The edit form should indicate what information is necessary.
- Upon successful submission of the users edit they will be redirected to the /submissions page.
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as missing an ice cream and/or vendor value.

## Delete

- As a logged in user, I can delete any of my ice cream submission forms via the /submissions page.

**Acceptance Criteria:**

- There will be a submission button on the top where the user can view all their submissions.
- The submissions page has a delete button on each created submission.
- Upon successful deletion the ice cream creation will no longer be in the submissions page.

# Ice Cream Reviews

## Create

- As a logged in user, I can submit ice cream reviews to be added to the website.

**Acceptance Criteria:**

- There will be a submissions button on the each ice cream.
- The ice cream page will feature the option to add a review.
- If the user is not logged in, they will be redirected to the login/sign-up page.
- The submit form should indicate what information is necessary.
- Upon successful submission the user will be redirected to the ice cream page.
- The user will see their review update on the ice cream page.
- Upon invalid submission the review form will re-render with error messages

## Read

- As a user, I can view the most recent reviews of a particular ice cream.

**Acceptance Criteria:**

- There should be a nav link to the /ice-creamId (\*\*maybe /:vendor/:ice-cream) page.
- Ice cream reviews should be displayed separately and link to pages that display their description and review data.

## Update

- As a logged in user, I want to be able to edit a review I've created.

**Acceptance Criteria:**

- There will be an update submission button on your submissions page allowing logged in users to update previous ice cream review submissions.
- The edit form should indicate what information is necessary.
- Upon successful submission of the users edit they will be redirected to the /profile page.
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as a missing field value.

## Delete

- As a logged in user, I can delete any of my reviews /:ice-creamId page.

**Acceptance Criteria:**

- There will be a review button on the top where the user can view all their reviews.
- The profile page has a delete button on any created reviews.
- Upon successful deletion the review will no longer be in the profile page.

# Top Rated (Review Feed) Page

### Read

- As a user, I can view the list of the top rated ice creams.

**Acceptance Criteria:**

- There should be a nav link to the `/top_rated` page.
- The page should display the list of top rated ice creams (sorted by `sum_of_rating /num_of_rating`)
- Each item in the list should have the following:
  - picture of ice cream
  - name of the ice cream with a link to the page that display its description and review data.
  - flavor

# Profile Page

## Create

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

**Acceptance Criteria:**

- There should be a sign up button in landing page, so that an unregistered user can start creating their own account.
- In the `/signup` page, there should be:

  - username field
  - first & last name field
  - location field
  - profile pic field
  - email field

- There should be a submit button to save the information
- Upon successful submission of the users edit, they will be redirected to the main page(`/`).
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as a missing field value.

## Read

- As a logged in user, I would like to be able to read my/others users' profile information so that I can see all the information regarding my/their account.

**Acceptance Criteria:**

- Logged in user should be able to see the user's icon(button) in nav bar, so that they can go to their own profile page (`/users/:userId`) from anywhere when clicked.

- There should be a profile header that displays the user's:
  - username
  - first & last name
  - location
  - total review
  - profile pic
  - badges (bonus)
  - friends (bonus)

- There should be the most recent reviews in the body of the page.

## Update

- As a logged in user, I would like to edit my profile page/settings so that I can keep my account up to date

**Acceptance Criteria:**

- Only the logged in user can see an edit button on their own profile page and it will take them to `/users/:userId/settings` when clicked.
- Upon being redirected to the account setting page they can update their:
  - username
  - first & last name
  - location
  - profile pic
  - email
- There should be an update button to save the change, and a cancel button to discard the change.
- Upon successful submission of the users edit they will be redirected to the `/profile` page.
- Upon invalid submission the user page will re-render with error messages.
- An invalid submission is defined as a missing field value.

## Delete

- As a logged in user, I would like to be able to change my account status to inactive so that I can take a break from Scooped.

**Acceptance Criteria:**

- There should be a button to deactivate their own account in the account setting page, will pop up a message to confirm deactivation of the account
- Once the 'Confirm' button is clicked, the account status should change to inactive and the user should be logged out and redirected to the home page(`/`) as an anonymous user.
- The deactivated user's profile and reviews won't be found in the app.
- If the inactivated user try to log back in, a message will pop up to confirm re-activation of the account.

# Friendships (BONUS)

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

