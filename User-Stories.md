# Login

##### As an authorized user I want to able to create a page and edit my page.

### Questions

-   Will the user enter a username or an e-mail address to login?
    -   The user will enter a valid e-mail/password combination to login
-   Which route(s) will be used for login?
    -   The user will login via the `/login` route
-   Which route(s) will the user be redirected to after successful login?
    -   The user will be redirected to the homepage located at the `/` route
-   What will happen if the user attempts to login with an e-mail that does not yet exist in the database?
    -   The user will see an error message on the page, `Invalid e-mail or password`
-   What will happen if the user attempts to login with an incorrect password?
    -   The user will see an error message on the page, `Invalid e-mail or password`
-   Will logging in utilize session-based or token-based authorization?
    -   Logging in will utilize session-based authorization

### Acceptance Criteria

1. Given that I'm an unauthorized user and
    - When I'm on the `/login` route
    - Then I am presented with a login form with e-mail, username and password fields, a "Login" button to submit the form
2. When I fill out and submit the form with an incorrect e-mail/password combination by pressing Enter or the "Login" button
    - Then I am presented with a red error message that states, `Invalid e-mail or password`.
3. When I fill out and submit the form with an e-mail that does not exist in the database by pressing Enter or the "Login" button
    - Then I am presented with a red error message that states, `Invalid e-mail or password`.
4. When I fill out and submit the form with a valid e-mail/password combination by pressing Enter or the "Login" button
    - Then I will be redirected to the `/` route (homepage)
5. Given that I am a logged-in/authorized user
    - When I refresh the homepage at the `/` route
    - Then I will see a "Logout" hyperlink at the top of the page
8. Given that I am a logged-out/unauthorized user
    - When I navigate to the homepage at the `/` route
    - Then I will see a "Login" hyperlink at the top of the page

# Signup

##### As an unauthorized user, I want to be able to sign up for the website to access Bloom's site building

### Questions

-   Will the user enter a username and an email address to signup?
    -   User will sign up with valid credentials
-   Will we confirm their password during signup?
    -   User will have to confirm their password
-   What routes will we use during signup?
    -   User will be directed to `/singup`
-   Where should they be redirected to after signup?
    -   User will be directed to `/`
-   What happens if the user with the username or email already exists?
    -   Display the message `Invalid login`
-   What happens if the user enters the wrong password confirmation?
    -   Display the message `Invalid login`

### Acceptance Criteria

1. Given that I'm a user who has not signed up yet and
    - When I'm on the /signup route
    - Then there will be a signup form with an email, username, password field, confirm password field and a "Sign Up" button to submit the form
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    - Then at the top of the form, I will see a red message `User with that email or username already exists.`
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
    - Then at the top of the form, I will see a red message `Password must be at least 6 characters long.`
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    - Then I will be redirected to the homepage at the `/` route
5. Given that I am a user that just signed up
    - When I refresh the homepage at the `/` route
    - Then I will still be logged in

# Logout

##### As a logged-in user, I want to logout via a button on the navigation, so that I can logout

### Questions

-   Will the user be able to see the logout button in the navigation bar?
    -   User will have access to `logout` in the nav bar
-   Where will the user be redirected once the logout button is pressed?
    -   User will be redirected to `/` page
-   What will happen to their session token?
    -   Session token will be destroyed

### Acceptance Criteria

1. When I press the logout button in the navigation bar
    - Then I will be redirected to the `/` route and my session token will be destroyed
2. Given that I am a logged out user
    - I will only be able to view content and my page and will not be able to edit it
3. Given that I am a logged out user
    - Then I will have have the option of logging in or signing up.


# Create a page

##### As a logged-in user, I want to be able to create a page

### Questions

-   Where will a logged in user be able to create a new page?
    -   Logged in user will be able to navigate to the build a page tab near
-   Are there required fields for a page?
    -   User needs both a venue location, and a profile image
-   When a user creates a page, will there be a default image?
    -   User will have the ability to choose between different preset images
-   What if the user wants to delete or cancel a project?
    -   User will see a delete button in the project page
-   What if the user wants to add images to their project?
    -   User will be able to add local images that will display in the project description.
-   When a user creates a new project, where will they be redirected?
    -   User will be redirected to the new project page `/:projectId`.

### Acceptance Criteria

1. Given that I'm a logged in user
    - Then I will be able to see and click on `Start a Project` button
2. When I clicked on `Start a Project`
    - I will be redirected to `/new-project` page with a form field of name and description, and project thumbnail. The name and description field will be required.
3. When I create a new project
    - Project will be associated with my user id is created and user will be redirected to the `/:projectId` page.
4. When I delete a project
    - Project will be deleted and user will be redirected to the `/` page
5. When I add images to the project
    - User will be prompted to add images from their local files, then they will be saved through AWS and displayed in the project feed

# Make a donation to the project

##### As a logged-in user, I want to be able to make donations

### Questions

-   Where will a logged in user be able to make a donation?
    -   Any user can navigate to specific project, and logged in users can donate or make a donation to the project
-   When making a donation, what will the user see?
    -   Users can add an amount they want to give along with an optional comment.
-   When a user makes a pledge, where will they be redirected?
    -   Users will be redirected the `/projectId` and they will see their comments on the comment feed in the project portion.

### Acceptance Criteria

1. Given that I'm a logged in user
    - Then I will be able click on `Donate` button
2. Given that I'm a logged out user
    - When I click on the `Donate` button, the login or signup modal will appear
2. When I clicked on `Donate`
    - Then a modal will appear with an amount to give, an optional comment, and whether or not the user wants to be anonymous
3. When submit a Donation
    - I will be redirected to the `/projectId` page, with the total amount updated and the number of pledges updated
4. When I submit an anonymous donation
    - If I make a comment, the user will have an anonymous title.

# Find projects by location

##### As a user, I want to be able to find projects by location

### Questions

-   What will the user see on the home page?
    -   User will see a list of projects in `createdAt` order.
-   What information will be displayed for each project on the home page?
    -   Users can see the thumbnail image of the project, the location, name, description, and current money raised for the project
-   Can the user filter projects?
    -   User can filter projects by location.
-   Can users search for projects
    -   There will be a search feature that will display each project related to the search input, that has direct links to the `/projectId`

### Acceptance Criteria

1. Given that I'm a user
    - Then I will be able to see all projects in the home page ordered by `createdAt`
2. When I filter by location
    - The feed on the home page displays the projects specific to the location selected below the navbar
3. When I select a project
    - User will redirected `/projectId` route
