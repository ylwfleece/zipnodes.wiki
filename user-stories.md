# Login

---

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my secure experience.

## Login Questions

- Will the user enter a username or an email address to login?

  - User will login via email and password / type indicator (nonprofit / node)

- What routes should we use for login?

  - Node will login via /login/node route
  - Nonprofit will login via /login/nonprofit route

- Where should the user be redirected after login?

  - User will be redirected to the "/" route

- Will we allow OAuth authentication via a third party?

  - No

- What happens if the user doesn't exist yet?

  - Display the message "User authentication failed. Please try again."

- What happens if the user enters the wrong password?

  - Display the message "User authentication failed. Please try again."

- Should this story include allowing a user to reset their password?

  - Not yet -- maybe in a future story

- Should logging in use session-based or use token-based authentication?
  - Token-based authorization 

## Login Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button

   - **Then** I will be redirected to the homepage at the "/" route.

5. **Given** that I am a logged-in user

   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in

6. **Given** that I am an unauthorized user
   - **When** I am at the "/login" route
   - **Then** I can click a button to register an account at the "/register" route

# Signup


As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access zipnodes.

## Signup Questions

- Will the user enter a username and an email address to signup?

  - The user will need an email address, first and last name to signup

- Will we confirm their password during signup?

  - Yes. We will require the user to enter their password twice.

- What routes should we use for signup?

  - We will use "/register" route

- Where should the user be redirected after signup?

  - The user should be redirected to "/" route

- Will we allow OAuth authentication via a third party?

  - Not yet -- maybe in a future story

- What happens if the user with the username or email already exists?

  - If the username exists, the user will be prompted with a message that says "That username already exists, please choose another"
  - If the email exists, the user will be prompted with a message that says "That email already exists, please choose another"
  - The correct form fields will not reset except for the ones that drew an error

- What happens if the user enters the wrong password confirmation?
  - The user will be prompted with a message that says "Passwords must match, learn to read before proceeding. This website is lost on you."

## Signup Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the /signup route
   - **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.

2. **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message User with that email or username already exists.

3. **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message Password must be at least 6 characters long.

4. **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button

   - **Then** I will be redirected to the homepage at the / route.

5. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the / route
   - **Then** I will still be logged in

# Demo User

---

As a first-time user who just wants to demo zipnodes, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access zipnodes without having to go through the trouble of creating a new account.

## Demo User Questions

- Will the user enter a username or an email address to login?

  - User will login via email 'demo@demo.com' and password 'password'

- What routes should we use for login?

  - User will login via /login route

- Where should the user be redirected after login?

  - User will be redirected to the "/" route

- Will we allow OAuth authentication via a third party?

  - Not yet -- we haven't learned it

- What happens if the user doesn't exist yet?

  - Display the message User authentication failed. Please try again.

- What happens if the user enters the wrong password?

  - Display the message User authentication failed. Please try again.

- Should this story include allowing a user to reset their password?

  - Not yet -- maybe in a future story

- Should logging in use session-based or use token-based authentication?
  - We will use token-based authorization for now

## Demo User Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **Given** that I am a logged-in user

   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in

# Logout

---

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Logout Questions

- how will the user logout?

  - by clicking a logout button

- where will the user redirect after logging out?

  - redirect to the root '/' route as an unauthorized user

## Logout Acceptance Criteria

1. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will activate the '/logout' path and redirect to home page as unauthorized user

2. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will redirect to the root '/' route


# Posts

As a logged-in nonprofit, I want to be able to post orders and reviews to the website via a form. As a logged-in node, I want to be able to apply to fill orders and post reviews via a form. 

## Questions
 * What routes will be used for posting?
    * The `/orders/new` route will be used for posting orders (by nonprofits)
     * `/orders` to post to database
    * The `/applications/new` route will be used for posting applications (by nodes)
     * `/applications` to post to database
    * The `/reviews/new` route will be used for posting reviews (by nonprofits/nodes)
     * `/reviews/` to post to database
 * What content will the post display?
    * Order: description of the order (task offered by nonprofit)
     * Who would be appropriate to apply to fill order
     * What is required to complete the task and receive the points
     * 
    * Applications: information needed by nonprofit to accept/reject application
    * Reviews: review of the receiver's performance
     * Did they adequately prepare/complete the task at hand?
     * Did they earn the karma?

## Acceptance Criteria
 1. Given that I'm a logged-out user and
    * I'm on the `/applications/new` or `/orders/new` route
     * Then I will receive an error that notifies me that I need to be logged in to post
     * And I will be redirected to the `/login` route
 2. Given that I'm a logged-in nonprofit and
    * I'm on the `/orders/new` route
     * Then I will see a form that allows me to create a new order
    * I'm on the `/reviews/new` route
     * Then I will see a form that allows me to create a new review
 3. Given that I'm a logged-in node and
    * I'm on the `/applications/new` route
     * Then I will see a form that allows me to create a new order
    * I'm on the `/reviews/new` route
     * Then I will see a form that allows me to create a new review
 5. When I try to submit a form without filling out a necessary field
    * Then I will see an error message at the top of the form that displays `Please provide ___ for the form`
 6. When I fill out the form and it is successfully submitted
    * Then I will be redirected to the `/[reviews/orders/applications]/:id` route to display details about the new submission


# Profiles

As a logged in user, I want to be able to view profiles with information relevant to my experience.

## Questions
 * What routes will be used for viewing profiles?
    * The `/nonprofits/:id` route will be used to view a nonprofit's profile
    * The `/nodes/:id` route will be used to view a node's profile
    * The `/orders/:id` route will be used to view an order's profile
    * The `/applications/:id` route will be used to view an application's profile
    * The `/reviews/:id` route will be used to view a review's profile

## Acceptance Criteria
 1. Given that I'm a logged-in user and
    * I'm on the `/nonprofits/:id` route
     * Then I will see the nonprofit's profile
      * Description, stats of orders, [etc.]
      * List of current orders
      * History of orders
    * I'm on the `/nodes/:id` route
     * Then I will see the node's profile
      * Skills, experience/karma, stats of applications, [etc.]
    * I'm on the `/orders/:id` route
     * Then I will see the order's profile
      * Description, specific requirements of order, [etc.]
     * If I'm a node
      * Then I will be able to click a button to fill out an application form
       * And if I applied to fill the order
        * Then I'll be able to click a link to view my application
     * If I'm the nonprofit who made the order
      * I will be able to see the applications made to my order and view them via a link
    * I'm on the `/applications/:id` route
     * Then I will see the application's profile
      * Description, application status, responses to requirements of corresponding order, [etc.]
     * If I'm the nonprofit who made the corresponding order
      * Then I'll be able to accept/reject the corresponding order
     * If I'm the node who made the application
      * Then I'll be able to edit/delete the application
    * I'm on the `/reviews/:id` route
     * Then I will see the review's profile
      * Review text and the relevant data

# Feed

As a logged in user, I want to see a feed of relevant data on the site's main page.

## Questions
 * What route will be used for viewing the feed?
    * The `/` route will be used to view the feed

## Acceptance Criteria
 1. Given that I'm a logged-in nonprofit 
    * And I'm on the main feed '/'
     * Then I will see my open orders and their relevant application data (sorted by updated date w/ newest at top)
      * I will be able to select an option to view a list of open applications 
 2. Given that I'm a logged-in node
    * And I'm on the main feed '/'
     * Then I will see all open orders from nonprofits in my zip code w/ links to their profiles


# Bonus / nice-to-have

# Search for nonprofits and nodes

As a logged-in node, I want to be able to search for nonprofits and their orders in my area. As a logged-in nonprofit, I want to be able to search for nodes in my area based on skill/experience/activity. 

## Questions
 * What routes will be used for searching?
    * The `/search/nonprofits/?=` route will be used to search for nonprofits and orders 
    * The `/search/nodes/?=` route will be used to search for nodes with relevant experience/skills/activity
 * What will users see after a search query?
    * Individuals will see relevant nonprofits and orders
    * Nonprofits will see relevant nodes
 * What will happen if you search a term with no matching results?
    * Users will see a message that states, `No results found`

## Acceptance Criteria
 1. Given that I'm a logged-in user and
    * I'm on the `/` route
     * Then I will see a search bar at the top of the page that I can fill out with a search term
     * And when I press `Enter`, I will be redirected to the `/search/[nodes/nonprofits]?=` route
    * I'm on the `/search/[nodes/nonprofits]?=` route
     * Then I will see a list of all search results matching the query


 




