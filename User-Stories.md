# Ice Creams
 
## Read
* As a user, I can navigate to a page that displays all the currently available ice creams on the website so I can keep up with recent trends.
### Acceptance Criteria:
* This will be the main page of the website.
* Ice Creams should be displayed separately and link to pages that display their description and review data.

## Create
* As a logged in user, I can submit ice cream creations to be added to the website with their associated vendor.
### Acceptance Criteria:
* There will be a submissions button on the navigation bar only available to logged in users named "Add New Ice Cream".
* The submissions page will feature a form where the user can fill out the ice cream and vendor information.
* The submit form should indicate what information is necessary.
* Upon successful submission the user will be redirected to the /submissions page.
* The user will see their submission update on the submissions page. 
* Upon invalid submission the submission form will re-render with error messages
* An invalid submission is defined as a missing ice cream or vendor value. 

## Update 
* As a logged in user, I can update any of my ice cream submission forms via the /submissions page. 
### Acceptance Criteria:
* There will be an update submission button on your submissions page allowing logged in users to update previous ice cream submissions.
* The edit form should indicate what information is necessary.
* Upon successful submission of the users edit they will be redirected to the /submissions page.
* Upon invalid submission the user page will re-render with error messages.
* An invalid submission is defined as missing an ice cream and/or vendor value. 

## Delete 
* As a logged in user, I can delete any of my ice cream submission forms via the /submissions page.
### Acceptance Criteria:
* There will be a submission button on the top where the user can view all their submissions.
* The submissions page has a delete button on each created submission.
* Upon successful deletion the ice cream creation will no longer be in the submissions page.

# IceCream Reviews

## Create
* As a logged in user, I can submit IceCream reviews to be added to the website.
### Acceptance Criteria:
* There will be a submissions button on the each IceCream.
* The IceCream page will feature the option to add a review.
* If the user is not logged in, they will be redirected to the login/sign-up page.
* The submit form should indicate what information is necessary.
* Upon successful submission the user will be redirected to the IceCream page.
* The user will see their review update on the IceCream page. 
* Upon invalid submission the review form will re-render with error messages

## Read
* As a user, I can view the most recent reviews of a particular IceCream.
### Acceptance Criteria:
* There should be a nav link to the /ice-creamId (**maybe /:vendor/:ice-cream) page.
* IceCream reviews should be displayed separately and link to pages that display their description and review data.


## Update
* As a logged in user, I want to be able to edit a review I've created.
### Acceptance Criteria:
* There will be an update submission button on your submissions page allowing logged in users to update previous IceCream review submissions.
* The edit form should indicate what information is necessary.
* Upon successful submission of the users edit they will be redirected to the /profile page.
* Upon invalid submission the user page will re-render with error messages.
* An invalid submission is defined as a missing field value. 

## Delete (BONUS)
* As a logged in user, I can delete any of my reviews /:ice-creamId page.
### Acceptance Criteria:
* There will be a review button on the top where the user can view all their reviews.
* The profile page has a delete button on any created reviews.
* Upon successful deletion the review will no longer be in the profile page.