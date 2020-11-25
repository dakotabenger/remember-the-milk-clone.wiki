# Login
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Questions
* Will the user enter a username or an email address to login?
   > User will login via username and password

* What routes should we use for login?
  > User will login via /login route

* Where should the user be redirected after login?
  > User will be redirected to the /all page

* Will we allow OAuth authentication via a third party?
> Not yet -- maybe in a future story

* What happens if the user doesn't exist yet?
> Display the message Invalid Login :( please try again.

* What happens if the user enters the wrong password?
> Display the message Invalid Login :( please try again.

* Should this story include allowing a user to reset their password?
> Not yet -- maybe in a future story

* Should logging in use session-based or use token-based authentication?
> We will use session-based auth for now

## Acceptance Criteria
1. Given that I'm a logged-out user and
 * When I'm on the /login route
 * Then there will be a login form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
* Then I will be redirected to the all page at the /all route.
5. Given that I am a logged-in user
* When I refresh the all page at the /all route
* Then I will still be logged in
6. Given that I am a logged-out user
* When I try to navigate to the homepage at the / route
* Then I will be redirected to the /login route

# Sign Up

As an unauthorized user I want to be able to sign up to the website via a form so that I can have access to the sites features. 

## Questions

* Will the user enter a username and an email address to signup?
* Will we confirm their password during signup?
* What routes should we use for signup?
* Where should the user be redirected after signup?
* Will we allow OAuth authentication via a third party?
* What happens if the user with the username or email already exists?
* What happens if the user enters the wrong password confirmation?

## Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
* When I'm on the /signup route
* Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message User with that email or username already exists.
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message Password must be at least 6 characters long.
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
* Then I will be redirected to the homepage at the / route.
5. Given that I am a user that just signed up
* When I refresh the homepage at the / route
* Then I will still be logged in

# Create Tasks

As a registered user I want to be able to create tasks so that I remember the stuff I have to do.

## Questions

* Will an unauthorized user be able to create tasks?
> No.

## Acceptance Criteria

1. Given that I am an authorized user what happens when I try to create a task
* A new task will be shown on the proper lists and on the /all route
2. Given that I am an unauthorized user what happens when I try to create a task
* User will be redirected to /login


# Delete Tasks

As a authorized user I want to be able to delete tasks so that they don't show up when they are finished

## Questions 
* How will you delete tasks?
> There will be a button to delete

## Acceptance Criteria

1. Given that I am an authorized user, what happens when I delete a task
* You will be redirected to the page you were already on.

# Update Tasks
As a user I would like to update tasks so that my tasks are able to be corrected for mistakes
## Questions 
* How will you update tasks?
> There will be an edit tasks button.

## Acceptance Criteria 
1. Given an authorized user, when the delete button is clicked
* Then the task will be deleted and the page will be reloaded

# View Tasks 
As a user I would like to view all tasks so that I know what needs to be done 

## Questions
* Will there be more then one route to view tasks?
> Yes there will be a /all route, an /list/:id route, and an /tag/:id route 

## Acceptance Criteria

# List Summary
As a user I would like to be able to see a summary of a list so that I can get an idea of its contents.

## Questions
* What will be displayed in the list summary?
> It's description, time, number of tasks and number of tasks completed.

## Acceptance Criteria







<!-- Jerzy's Portion Start -->

# Bonus: Subtasks

# Create Subtasks
As an authorized user, I want to break down a large task into its smaller components.

## Questions
* Will I be able to add subtasks to a subtask?
    > No.

* Will I be able to attach files to the subtask?
    > No.

* What information can I include as a subtask?
    > Any information that can be entered into the task field can be entered into the subclass field.

* Will there be a maximum amount of subtasks that can be entered for each task?
    > No.

* Is the subtask a mandatory field?
    > No.

## Acceptance Critera
1. When the subtask is not given a name...
    * You will receive an error message of "subtask name required."
2. When a subtask is created without indicating the parent class...
    * You will receive an error message of "Parent task required."
3. When the subtask name is greater than 250 characters.
    * You will receive an error message of "Subtask name is greater than 250 characters."
4. Given that the subtask is submitted within acceptable parameters...
    * The subtask will appear under the main task

# Delete Subtasks
As an authorized user, I want to be able to delete a subtask individually, or through cascade deletion if the parent item is removed.
## Questions
* Will there be a delete button under each subtask?
    > Yes
* Where will the delete button reside?
    > Immediately to the right of the subtask.
* Will there be confirmation for deleting the subtask?
    > Not explicitly. The subtask will no longer be visible.
* What will happen if the parent task is deleted?
    > The associated subtasks will be removed via cascade deletion.

## Acceptance Criteria
1. When I attempt to delete an invalid subtask.
    * An error will occur

# Update Subtasks
As an authorized user, I want to be able to update the name of the subtask as well as indicate if the subtask has been completed.

## Questions
* How will a completed subtask be indicated?
    > The user will click a checkbox, and the subtask will then have strikethrough text.
* Will I be able to edit the content of my subtask?
    > Yes, you will be able to edit the text. 
* Will there be an edit button?
    > No, you will be able to select the text to edit

## Acceptance Criteria
1. When I completely remove the text from the subtask...
    * The subtask will be treated as if it were deleted.
2. When the updated subtask is greater than 250 characters...
    * The user will receive an error message.

# View Subtasks
As an authorized user, I want to be able to see the subtasks that make up a specific task.

## Questions
* How will I be able to see the subtask?
    > The subtasks will become visible after clicking on the main parent task.
* Will I be able to see previously completed subtasks?
    > Yes. Subtasks will be visible and will be crossed out. 

# Acceptance Criteria
1. When I finish a subtask and press the checkbox...
* The text will become crossed out.

2. When the parent task is completed but a subtask is not...
* No changes to the state of the subtasks

3. When all of the subtasks are marked completed...
* No changes to the state of the parent task.

<!-- end Jerzy's part  -->

<!-- Start Ari's part -->

# Create Lists
As an authorized user, I want to be able to create personal to do lists so that I can remember the tasks I need to complete.

## Questions
* What types of lists will the user be able to create?
    > The user will be able to create lists for different days, as well as separate lists for their personal task and work related tasks.
* Will other user be able to view my list?
    > Other users will only be able to view lists that have been shared with them.

# Acceptance Criteria
1. When a user creates a list...
    * the list will be available for them to view under their lists.
2. When a user shares a list with another user.
    * The list will automatically be shares with the other user.


# Deleting Lists
As an authorized user, I want to be able to delete lists, so that I can get rid of lists that I am no longer using.

## Questions
* Will there be a way to recover lists the user has deleted?
    > There will not be a way to recover lists deleted by the user.
* Will lists that are shared be deleted for both users?
    > Lists that are shared between two users will still be available to the user who didn’t delete the list.

## Acceptance Criteria
1. When a user list is deleted...
    * Then the user will permanantly no longer be able to view the deleted list.

# Updating Lists
As an authorized user, I want to be able to update my pre-existing lists so that I can add tasks to my lists as I think of them.

## Questions
* How much to do I have to be able to update a preexisting list?
    > A user can update a preexisting list at anytime.
* How many updates can a user make to a list?
    > As many as they would like.
* Who is able to update shared lists?
    > Each user with access to a shared list will be able to update features on the shared list.

## Acceptance Criteria
1. When a user updates a list, the update will show on the list...
    * Instantly.

# List Templates
As an authorized user, I want to be able to change the view of my list template so that my list can be more cohesive with the general schema of my computer.

## Questions
* What types of list view options will the user have?
> The user will be able to choose from either a dark or light list schema

## Acceptance Criteria
1. When a user chooses a dark theme template...
    * Their list will display using the theme they have chosen.
2. When a user chooses a light theme template...
    * Their list will display using the theme they have chosen.


<!-- End Ari's part -->

<!-- Start Arjun's part -->

# Search Tasks	
 As an authorised user, I want to search for a task, so that I can access my task.

## Questions  
Will the user have a search bar to enter a task?
User will have a search bar to enter task.
>  What routes should will be used for the search?
User will search via search bar and search button.
>  Where should the user be redirected after the search?
User will be redirected to the task that matches input. 

## Acceptance Criteria 
1. Given: The user has navigated to the search bar in the home page
2. When: The user inputs task
3. Then: The webpage redirects to specified task



# Search Lists
As an authorised user, I want to search for a list, so that I can access my list.

## Questions
Will the user have a search bar to enter a list?
User will have a search bar to enter list.
> What routes should will be used for the search?
User will search via search bar and search button.
>  Where should the user be redirected after the search?
User will be redirected to the list that matches the input.

## Acceptance Criteria
1. Given: The user has navigated to the search bar in the home page
2. When: The user inputs list
3. Then: The webpage redirects to specified list


# SmartAdd 
As an authorised user, I want to use SmartAdd to add task properties with specified words, so that I can access specific task properties.

## Questions  
Will the user have an add icon to add specified task properties?
User will have an add button to add task properties.
> How will the user specify what task properties they want to add?
User will specify words that they want and words they don’t want.
> Where should the user be redirected after the add?
User will be redirected to specific task properties.

## Acceptance Criteria
1. Given: The user has navigated to the smart list icon 
2. When: The user inputs words they want and words they don’t want for task properties 
3. Then: The webpage redirects to specified task properties


<!-- End Arjun's part -->
