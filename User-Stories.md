# List of user stories for each feature and their respective acceptance criteria

## Users

### Registering
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a registration form.
    * When I'm on the ```/register``` page:
        * I would like to be able to enter my email, name, age, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
### Logging in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form accessed by a button on the navigation bar.
    * When I'm on the ```/login``` page:
        * I would like to be able to enter my username and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the login form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the login form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid username.
            * So that I can try again without needing to refill the field I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the ```/register``` and ```/login``` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the ```/register``` or ```/login``` pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Logging Out
* As any user, I want to log out via an easy-to-find logout button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to homepage.
            * So that I can easily log out to keep my information secure.

## Posts
### Creating Posts
* As a logged in user, I want to be able to create new posts.

### Viewing Posts
* As a logged in user, I want to be able to view my posts and other users' posts.
  
### Updating Posts
* As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post.
    * When I'm on the ```/posts/:id``` pages:
        * I can click "Edit" to change the title/description of the posts and the party status.
        * I can click "Edit" to delete posts.
 
### Deleting Posts
* As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post.
    * When I'm on the ```/posts/:id``` pages
        * I can click "Delete" to remove one of the posts I created.
            * Deleting a Post deletes the party associated with that post
            * So that I can fix any errors or update my posts.

## Comments
### Creating Comments
* As a logged in user, I want to be able to create new comments on posts.

### Viewing comments
* As a logged in user, I want to be able to view my comments and other users' comments.
  
### Updating comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment.
    * When I'm on the ```/posts/:id``` pages:
        * I can click "Edit" to change the content of the comments and the party status.
        * I can click "Edit" to delete comments.
 
### Deleting comments
* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the post.
    * When I'm on the ```/posts/:id``` pages
        * I can click "Delete" to remove one of the comments I created.
            * So that I can fix any errors or update my comments.

## Profile
### Creating Profile
* As a logged in user, I want to be able to create a profile.
    * When I sign up a profile is created for me
### Viewing Profile
* When I'm on the ```users/:id``` page:
        * I can view my posts, information, and comments
            * So that I can access edit/delete functionality for comments/posts easily
### Updating Profile
* As a logged in user, I want to be able to edit my Profile by clicking an Edit button associated with the profile.
    * When I'm on the ```/users/:id```
        * I can click "Edit" to update the information associated with my profile
        * When I open the form to edit, it will repopulate my original profile's details.
            * So that I can easily keep my profile up to date.
### Deleting Profile
* As a logged in user, I want to be able to delete my profile
    * When I'm on the ```/Profile/:id``` page:
        * I can click "Delete" to remove my entire account.
        * Upon deletion, I can sign up again on th website to create a new profile

## Parties
### Creating Parties
* As a logged in user, when I create a post, it creates a party for the activity detailed in the post.
### Viewing Parties
* When I'm on the ```posts/:id``` page:
        * I can view party members and request to join other peoples' parties
        * If the post belongs to me, I can view the status of the party
### Updating Parties
* As a logged in user, I want to be able to edit my Party status for each post that I created, as well as respond to other people's posts