# Users
###  Demo User
* As a new user, I should be able to click a "demo user" button to quickly access and browse the site as a guest.
  * The "demo user" button will be in the login screen.
###  Sign Up
* As a new user, I should be able to create an account which will allow me to use the site's features.
  * The sign up modal should validate data to prevent any bad data from being entered.
  * After sign up, I should be on the home page as a logged in user.
###  Log In
* As a registered user, I should be able to log in to the site through the log in modal.
  * If entered credentials are incorrect, it should prevent a log in.
  * After entering the correct credentials, I should be in the home page now as a logged in user.
###  Log Out
* As a logged in user, I should be able to log out of the site using the log out button in the profile dropdown.
  * After being logged out, I should be redirected to the home page as a logged out user.
# Boards
###  Create a board
* As logged in user in the `/boards` page, I should be able to create a board
  * There will be a button to create a board which will allow me to enter a title and choose its theme.
###  Read boards
* As logged in user in the `/boards` page, I should be able to see all my boards
  * The boards with their corresponding themes and titles will be neatly displayed in a row
    * On the `/boards/:id` page, I should see the board itself with its lists being displayed
###  Update boards
* As logged in user in the `/boards` page, I should be able to edit my boards
  * I should be able to choose and edit a specific board by using a corresponding button
###  Delete a board
* As logged in user in the `/boards/:id` page, I should be able to remove a board
  * I should see the lists inside the board before I delete it, so there are no unintentional deleted lists.
# Lists
###  Create a list
* As a logged in user in the `/boards/:id` page, I should be able to create/add a list on my current board
  * There should be a button that allows me to enter a title and choose a theme which should create a blank list
###  Read lists
* As a logged in user in the `/boards/:id` page, I should be able to see all the lists on my current board
  * Lists should be individual columns displayed neatly in a row
    * Each list should have their own cards
###  Update a list
* As a logged in user in the `/boards/:id` page, I should be able to edit the lists on my current board
  * I should be able to edit the title and its theme/color
###  Delete a list
* As a logged in user in the `/boards/:id` page, I should be able to remove a list from my current board
  * There should be a corresponding button that will delete the list from the board