# Splash Page
As an unregistered user, I want to be able to see the sign up links, login links, and demo user options in the navigation bar, as well as a summary feature / about.
* I would like to be informed about what the application generally is and any previews of its features before signing up

# 1) Authentication and Setup

### Replace default README File

- As a Project Manager, I want to see a completed README file
  - So that I can understand more about the application

- Acceptance Criteria:
  - [ ] Readme is located at the root of the project, the file has been updated with the info from the wiki. 

### Replace default favicon file
- As a project manager, I want to see an updated favicon
  - So that I can easily identify the application in the list of tabs

- Acceptance Criteria
  - [ ] Favicon has been updated from the default icon provided by the project starter, with Chef's-book's logo

### Navigation Bar
- As a user I want to see a navigation bar at the top of the page
  - so that I can easily navigate around the website

-   Acceptance Criteria:
    -   [ ] At the top left corner of the page, there should be logo, that could take me to the home page. On the right side there should be Signup/Login buttons
        -   [ ] As an unregistered and unauthorized user: a Log In button, a signup button and a demo button.
        -   [ ] As a registered and authorized user: The username displayed, and a Log Out button.

### About Section on the Home Page

-   As a Developer, I want to display links to my GitHub and LinkedIn profiles...
    -   so that prospective hiring managers can learn more about me after looking at my project.
-   Acceptance Criteria:
    -   [ ] There're links to creator's LinkedIn and GitHub profiles on the homepage of the application.

### Sign Up

-   As a User, I want to create an account...
    -   So I can seamlessly access the site's functionality.

-   Acceptance Criteria:
    -   [ ] A button appears in the navigation for Sign Up (only when not already logged in)
    -   [ ] When clicking the button the modal sign up form is shown.
        -   [ ] The form contains clear labeled fields: username, email, password, and confirm password
        -   [ ] The form has a "Sign Up" button"
        -   [ ] There is also a "Cancel" button that closes the modal
    -   [ ] After filling out the form and clicking a Submit button an account is created.
    -   [ ] The user is redirected to the home page after a successful account creation.
    -   [ ] The profile buttons (Grocery List, Recipe Box and a small gear with logout button ) will be displayed for the logged in user in the right part of tne navbar.
    -   [ ] If the form was submitted with invalid data, the form should re-render with error messages and pre-populated fields excluding password and confirmed password.
        -   [ ] If an email address or username is already in use, proper error message is shown on the Signup form

### Login Functionality

-   As a [pre-register] User, I want to login with my previously created account ..
    -   So that I can seamlessly access the site's functionality.
 
-   Acceptance Criteria:
    -   [ ] A button appears in the navigation for Log In (only when not already logged in)
    -   [ ] When clicking the button a modal login form is shown.
        -   [ ] The form contains clearly labeled fields: email address, password
        -   [ ] The form contains clear labeled fields: email address, password
        -   [ ] The form has a "Log In" button
        -   [ ] The form has a "Cancel" button that closes the modal without logging in.
    -   [ ] After filling out the form with username/email address and password and clicking a Login button the user is logged in.
    -   [ ] The user is redirected to the homepage after logging in.
    -   [ ] The user can visually identify they’ve been logged in by changed content displayed in the navigation bar.
        -   [ ] The signup and log-in buttons will no longer be visible. Grocery List, Recipe box and gear icon (there is a dropdown menu with Logout button) are visible.
    -   [ ] If the form was submitted with invalid data, the form should re-render with error messages.

### Logout Functionality Complete

-   As a Logged in User, I can log out of my account...
    -   so I can keep my information secure after I am finished using the website 

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation(in the dropdown under the gear icon) for Log Out (only when logged in)
        -   [ ] The navbar is correctly displayed on all page views of the website 
    -   [ ] When clicking this button the session ends and the user is logged out.
        -   [ ] After logging out, the user should be redirected to the home page.
        -   [ ] After being redirected, the navbar should now show a Login/Signup button, and no Grocery List, Recipe Box or gear icon in the navbar.
    -   [ ] After logging out, when traveling to other pages in the app the user does not appear to be logged in.
    -   [ ] The logged out user can log in with a separate account without issue.

### Demo Login Functionality Complete

-   As a Project Manager [or New User], I can use a Demo Account...
    -   so that I can use the application without having to use the signup form [or logging in].

-   Acceptance Criteria:
    -   [ ] A link/button appears in the nav bar titled “Demo Login” (only when logged out).
    -   [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account) without the need to fill out the signup/login form.
    -   [ ] The user is redirected as if they successfully completed the Log In form.
    -   [ ] As a demo user, I should have access to the same functionality and views as any other user logged into the site
        -   [ ] Specifically, I should have access to seeded demo Grocery List, Recipe Box and be able to edit seeded/delete demo notes

### Auth Styling Complete

-   As a User, I would like to see at least basic styling on the signup and login forms...
    -   so that the application doesn’t appear too similarly to the default application provided.

-   Acceptance Criteria:
    - [ ] Sign up and Login forms have been styled appropriately.

# 2) Recipe page

### `READ` Single recipe page
- As a logged-in user I want to be able to see a single recipe page with all the info relevant to the given recipe..
  - so I could easily see all the ingredients and cooking steps that are necessary to prepare delicious meal

- Acceptance Criteria:
  - [ ] Clicking on the recipe redirects user to the single recipe page
  - [ ] The name of the dish, photo, required ingredients and steps to prepare are shown.
  - [ ] Under the ingredients list there is a button "Add to grocery list" to add all the ingredients to the grocery list
  - [ ] Under the preparation steps there is a block with an input box for notes and all recipe's notes 


# 3) Recipe Box

### `READ` List of user's recipes

- As a logged in user I want to be see all my recipes
  - so I can easily choose what to cook for the next meal.

- Acceptance Criteria:
  - [ ] Clicking to the Your Recipe Box button takes the user to the Recipe Box page
  - [ ] All the custom recipes created by user are shown
  - [ ] Clicking on the recipe image is taking to the single recipe page.

### `CREATE` Add a custom recipe

- As a logged in user I want to be able to create my own recipe..
  - so I can store all my favorite recipes in one place.

- Acceptance Criteria:
  - [ ] Under the navigation bar there should be a button ("+Add Custom Recipe").
  - [ ] After clicking on the button the the modal with input fields for the new recipe is shown.
  - [ ] There are a Submit and Cancel buttons on the form.
  - [ ] After successful submission new recipe is created and is listed on the Recipe box page.
  - [ ] Cancel button closes the form without creating new recipe

### `UPDATE` Edit a custom recipe
  
- As a logged-in user I want to edit my own recipes
  - so I could easily adjust ingredients/instructions for a recipe in order to have only 'working' recipes in my cookbook

- Acceptance Criteria:
  - [ ] On each Custom recipe card there should be Edit button (pencil and note icon)
  - [ ] Clicking the button will trigger the pre-populated modal for editing recipe to show up
  - [ ] There are Edit and Cancel buttons on the form
  - [ ] Clicking Edit button updates the recipe, clicking Cancel button closes the modal without changing the data.

### `DELETE` Delete a recipe from the Recipe box

- As a logged-in user I want to be able to delete recipes from my Recipe box...
  - so I don't store the recipes I tried and didn't like

- Acceptance Criteria:
  - [ ] In the top right corner there is a small "x" icon that is a Delete button.
  - [ ] After clicking the Delete button  confirmation modal is shown.
  - [ ] On the confirmation modal there are buttons Delete and Cancel.
  - [ ] Clicking The Delete button removes the recipe from the Recipe box.
  - [ ] Clicking Cancel Button closes the modal without deleting recipe.

# 3) Notes

### `READ` List of all notes

- As a logged-in user I want to be able to navigate to the recipe's page and see all the notes left by other users
  - so I could decide whether I like this recipe or if I should modify it in some way

- Acceptance Criteria:
  - [ ] On the recipe page under the recipe info there is a list of all notes associated with the given recipe

### `CREATE` Create a note on the single recipe page

- As a logged-in user I should be able to leave a note on the recipe...
  - so I could share my experience cooking this particular dish

- Acceptance Criteria:
  - [ ] There is an input box on the single recipe box for entering the text
  - [ ] There is an "Add note" button, which is disabled when there is no text inside the input field.
  - [ ] After clicking "Add note" the new note is shown at the very top

### `UPDATE` Edit a note

- As a logged-in user I want to be able to edit a note I left on the recipe page
  - in case I made some mistakes when I created the note

- Acceptance Criteria:
  - [ ] There is a pencil icon on the note, where the logged-in user is the author
  - [ ] Clicking the pencil brings user to a pre-populated input for editing a note
  - [ ] There are Edit and Cancel buttons
  - [ ] Clicking Edit button updates the note
  - [ ] Clicking Cancel button deletes the text from the input field without modifying Note data

### `DELETE` Delete a note

- As a logged-in user I want to be able to delete my own notes
  - in case I changed my mind on leaving a note

- Acceptance Criteria:
  - There is a trash bin icon on the note (next to the pencil), where the logged-in user is the author
  - [ ] After clicking the Delete button  confirmation modal is shown.
  - [ ] On the confirmation modal there are buttons Confirm and Cancel.
  - [ ] Clicking The Confirm button removes the note from the list of notes
  - [ ] Clicking Cancel Button closes the modal without deleting recipe.

# 4) Grocery List

### `READ` Display user's Grocery List

- As a logged-in user I want to see recipe's ingredients in my grocery list..
  - so I could check if I have all the necessary items in the fridge to cook a nice meal

- Acceptance Criteria:
  - [ ] There is a button in the nav bar Saying "Grocery List"
  - [ ] Clicking the "Grocery List" brings up a modal with user's grocery list 
  - [ ] All items in the grocery list organized by recipes. There is a recipe name with small arrow icon. Clicking icon shows the recipe ingredients.

### `CREATE` Add items to the Grocery List

- As a logged-in user I want to add recipe's ingredients to my grocery list
  - so I could buy all the necessary items before cooking the delicious meal

- Acceptance Criteria:
  - [ ] On the single recipe page there is a button "Add to the Grocery list"
  - [ ] Clicking on the button adds all the ingredients to the Grocery List 
  - [ ] After the adding the button disappears. The "In the Grocery List" sentence is shown. 

### `DELETE` Delete items from Grocery List
- As a logged in user I want to delete items from my grocery list (in bulk or item by item)
  - so my list would show only ingredients that I don't have at home and really need to buy.

- Acceptance Criteria:
  - [ ] Next to the recipe title there is a 'Remove" button. that deletes the ingredients for the given recipe.
  - [ ] On the left to the name there is a "v" icon that brings all the ingredients for the given recipe.
  - [ ] Next to each ingredient there is an "x" icon. Clicking the icon removes ingredient from the Grocery list.
  - [ ] If all the ingredients from the recipe is deleted the recipe title is gone from the grocery list.
