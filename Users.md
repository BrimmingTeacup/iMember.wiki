## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website with a sign up form
    * When I'm on the ```/newUser``` page:
        * I would like to enter my email, username, and password on an easy to read form.
        * I would like to be logged in upon completing the form
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate my form with my valid entries (excluding password) so I can try again without having to refill it.
    * 'Sign in with Apple' button, that leads to a page that says 'We don't want your actual info.'

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the ```/login``` page
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form so I can seamlessly access the sites functionality
    * When I enter invalid data on the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.
        
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the ```/signup``` and ```/login``` pages.
* Have the core functionality unavailable until you've signed up, logged in, or logged in as Demo User.
* When I'm on either the /signup or /login pages
    * I can click on a Demo User button to log me in and allow me access as a normal user
    * So that I can test the site's features and functionality without needing to stop and enter credentials.
    
### Log Out 
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site
        * I can log out of my account and be redirected to the front page with the login, signup, and demo user button.
            * so that I can easily log out to keep my information secure.
            * User will receive a logout confirmation notification upon logging out.
            
## iMember

### Create Task
* As a logged in user, I want to be able to add a Task to a To-Do List.
    * When on the logged in front page, be able to click an input field and click a button that says create task
        * Then be redirected to the ```/editTask``` page
    * And assign it different attributes such as
        * Due date
        * Start date
        * Priority
        * Add to List or add Tag
        * Repeat
        * Location
        * Time estimate
        * Give to ```other user```
        
### Create List
* As a logged in user, I want to be able to Create a named List to add tasks to.
    * From the side nav bar of the main page
    * With a button to create List
        * redirects to that list
        
    
### Edit Task
* As a logged in user, I want to be able to edit a task I have already created
    * By clicking on the task in any of my lists
        * And editing any of the values from Create Task

### Delete Task
   * As a logged in user, I want to be able to delete a task.
       * By clicking a task in any of my lists and clicking a delete button
       * User will then get a deletion confirmation notification upon deletion
  