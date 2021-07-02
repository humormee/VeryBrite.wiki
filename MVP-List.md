VeryBrite is a website that lets you, a now healthy and definitely vaccinated person, find an event near you. Users are able to both register for and host events. Congrats on taking your first step for re-entering society!

### 1. Hosting on Heroku(0.5 days)
### 2. Splash/Authentication(2 days)
* Logged in and logged out users will have different displays when entering the main webpage.
* If a user is not logged in, they will have two buttons to: 
    * register as a new user
        * if valid a valid (unique) username and password (greater than 6 characters) are entered, user will be redirected to events show page
        * if invalid inputs, a new sign up page will be rendered with error messages
    * log in with email/username and password
        * if any credentials are not matched in the database, an error message will appear and they will be
        * if all credentials are matched, the user will be redirected to the event index page
    * A demo login is also available
        * this let's potential new users/guests to access the site without logging in
        * demo login does not provide access to registration or event hosting
### 3. Events (2 days)
* Users will be able to post their own events and see other posted events
* A full **C**reate, **R**ead, **U**pdate and **D**estroy (CRUD) cycle functionality is available for clients' own events
* Users are only able to read other posted events
### 4. Registration / Tickets (2 days)
* To attend events, users must first register for said event
* Registration will require users to enter account information for verification
* Once registered, a unique ticket is generated for the attendee
* Users are able to see all tickets and events in which they registered
### 5. Categories (2 days)
* Logged in users will have the ability to search for events through categories
* Logged in users can select one of several categories in order reduce the amount of search results 
### 6. Bookmark Events (1 day)
* Logged in users will have the option to bookmark event webpages
* A bookmarked event url is saved in the users account for easy access
### 7. Production README

## Bonus

***

### Google Maps Integration
* Logged in users have access to an interactive map, provided by google maps API, that displays the physical location of the events.

### Search
* A search bar lets logged in users search events by title
* Partial matches are rendered to the screen
