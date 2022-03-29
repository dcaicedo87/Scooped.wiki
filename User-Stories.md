# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
        - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form 
      with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
        - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
      my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup 
  and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter 
          credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the home page displaying recently reviewed albums.
        - So that I can easily log out to keep my information secure.

## IceCream Reviews

### Create
* As a logged in user, I can submit IceCream reviews to be added to the website.
### Acceptance Criteria:
* There will be a submissions button on the each IceCream.
* The IceCream page will feature the option to add a review.
* If the user is not logged in, they will be redirected to the login/sign-up page.
* The submit form should indicate what information is necessary.
* Upon successful submission the user will be redirected to the IceCream page.
* The user will see their review update on the IceCream page. 
* Upon invalid submission the review form will re-render with error messages

### Read
* As a user, I can view the most recent reviews of a particular IceCream.
### Acceptance Criteria:
* There should be a nav link to the /ice-creamId (**maybe /:vendor/:ice-cream) page.
* IceCream reviews should be displayed separately and link to pages that display their description and review data.


### Update
* As a logged in user, I want to be able to edit a review I've created.
### Acceptance Criteria:
* There will be an update submission button on your submissions page allowing logged in users to update previous IceCream review submissions.
* The edit form should indicate what information is necessary.
* Upon successful submission of the users edit they will be redirected to the /profile page.
* Upon invalid submission the user page will re-render with error messages.
* An invalid submission is defined as a missing field value. 

### Delete (BONUS)
* As a logged in user, I can delete any of my reviews /:ice-creamId page.
### Acceptance Criteria:
* There will be a review button on the top where the user can view all their reviews.
* The profile page has a delete button on any created reviews.
* Upon successful deletion the review will no longer be in the profile page.


# Games 
 
## Read
* As a user, I can navigate to a page that displays all the currently available games on the website so I can keep up with recent trends.
### Acceptance Criteria:
* There should be a nav link to the /games page.
* Games should be displayed separately and link to pages that display their description and review data.

## Create (BONUS)
* As a logged in user, I can submit games to be added to the website by an administrator so I can complete the sites collection of good games.
### Acceptance Criteria:
* There will be a submissions button on the nav bar taking logged in users to a /submissions page.
* The submissions page will feature the option to request a game to be added to the GoodGames catalog.
* If the user is not logged in, they will be redirected to the login/sign-up page.
* The submit form will have options for the Name and the user's Review of the game.
* The submit form should indicate what information is necessary.
* Upon successful submission the user will be redirected to the /submissions page.
* The user will see their submission update on the submissions page. 
* Upon invalid submission the submission form will re-render with error messages
* An invalid submission is defined as a missing game name value. 

## Update (BONUS)
* As a logged in user, I can update any of my game submission forms via the /submissions page. 
### Acceptance Criteria:
* There will be an update submission button on your submissions page allowing logged in users to update previous game submissions.
* The edit form will have options for the Name and an option user Review of the game.
* The edit form should indicate what information is necessary.
* Upon successful submission of the users edit they will be redirected to the /submissions page.
* Upon invalid submission the user page will re-render with error messages.
* An invalid submission is defined as a missing game name value. 

## Delete (BONUS)
* As a logged in user, I can delete any of my game submission forms via the /submissions page.
### Acceptance Criteria:
* There will be a submission button on the top where the user can view all their submissions.
* The submissions page has a delete button on any created submission.
* Upon successful deletion the game will no longer be in the submissions page.
