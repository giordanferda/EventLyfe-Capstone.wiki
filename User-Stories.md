#Welcome to the EventLyfe User Story Page
# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

##Event Page

### Creating Events

* As a logged-in user I want to be able to post new Events
* I should be able to see an input box where I can pass information in to create that event.

### Viewing Events

* As a logged-in/ logged-out user I want to be able to see these Events
* I want to be able to see all events on the '/events' page.
* I also want to be able to see a single event on the '/events/<:id>' page.

### Updating Events

* As a logged-in user I want to be able to edit the event I created.
* I want to be able to edit on the '/events/<:id>' page.

### Deleting Events

* As a logged-in user I want to be able to delete the event I created.
* I want to be able to delete the event on the '/events/<:id>' page.

## Reviews

### Creating a Review

* As a logged-in user I want to be able to create a review on the '/events/<:id>' page
* As a logged-in user I shouldn't be able to leave a review on my own event.
* As a logged-in user I shouldn't be able to leave more than one review per Event.

### Viewing a Review

* As a logged-in / logged-out user I want to be able to see Reviews that other people had to say about the event on the '/events/:<id>' page.
* As a logged-in user I want to be able to see a My Reviews tab in the profile Dropdown in the Navigation Bar, once clicked I am able to see the reviews that I left for the event.
* As a logged-in user I want to be able to See my review under the Review section in the '/events/:<id>' page


### Updating a Review
* As a logged-in user I want to be able to go to the '/events/:<id>' page and click on the Edit Review Button and update my review there.
* As a logged-in user I want to be able to go to the profile dropdown, and click on the My Reviews tab to then edit my review there.

### Deleting a Review
* As a logged-in user I want to be able to go to the '/events/:<id>' page and click on the Delete Review Button and Delete my review there.
* As a logged-in user, I want to be able to go to the profile dropdown, click on the My Reviews tab to then Delete my review there.
