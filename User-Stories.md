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








<!-- Jerzy's Portion Start -->

# Bonus: Subtasks

# Create Subtasks
As an authorized user, I want to break down a single large task into its smaller steps.

## Questions
* Will I be able to add subtasks to a subtask?
    > No.

* Will I be able to attach files to the subtask?
    > No.

* What information can I include as a subtask?
    > Any information that can be entered into the task field can be entered into the subclass field.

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

<!-- end Jerzy's part  -->
