# App Users:

_As a user, I want to be able to see mountain conditions and groups of people visiting ski resorts so that I can connect with other app users._

Discussion
* Technical approach: 
    * Call to weather API
    * Response which we will format and display
    * Check database for group who has opted in and display each group
* Estimate: 
    * Medium


***


_As a user, I want to have login access to the application so that I can access application features. _

Discussion
* Technical approach:
    * Store all users in database 
    * Implement Spring authentication 
    * Utilize hashing for passwords
* Estimate: 
    * Medium / Hard


***


_As a user, I want to be able to create groups / trips at specific ski resorts to host snowboard meetups for a given time period. _

Discussion
* Technical approach:
    * Could use Ajax to efficiently update the page and acquire new group data
* Estimate:
    * Medium


***


_As a user, I want to be able to join groups that aren’t full so that I can connect with other snowboarders and skiers._

Discussion
* Technical approach:
    * Button that knows that group’s id
    * Takes that user ID and creates a relation in our table
    * Updates group detail page with relevant profile data
* Estimate: 
    * Low


***


_As a user, I want to have a map of all of the resorts in my general vicinity so that I can pick a place that I want to go. _


Discussion
* Technical approach:
    * API call to google maps
    * Location information from device
    * Receive back a map displaying / highlighting where resorts are
* Estimate: 
    * Medium / hard



***


_As a user, after creating the group, I want to have the ability to edit group details (potentially remove users from group.)_


Discussion
* Technical approach:
    * Request must come from user who created group. (Auth)
    * Graphically — owner of group should have remove option next to users within the group
    * User gets removed from group, they can’t rejoin it (stretch)
    * Delete the user with matching ID from group / trip database
* Estimate: 
    * Hard


# Developers:


_As a developer, I want the flow of the website to make sense, such that the user experience is enjoyable. _


Discussion

* Technical approach:
    * Make sure routes go to relevant next page based on user input.
    * Utilize sensible redirects
    * Storyboarding through our app makes intuitive sense
    * Add a navigation bar / menu for easy navigation wherever you are in the site
* Estimate: 
    * Low


***



_As a developer, I want our database and view progression to have parallel structures so that we can streamline organization of both._ 


Discussion
* Technical approach:
    * Storyboarding and planning prior to making tables
    * (Let Spring handle relations as much as we can)
* Estimate: 
    * Low 


***



_As a developer, I want to use authorization in my website so that non-registered users don’t have access to the things that they shouldn’t. _


Discussion
* Technical approach:
    * No join group button for non-signed in users
    * No sign up for those who are logged in
    * Non-signed in users can’t create groups
    * Non-group creators cannot delete other members from groups
* Estimate: 
    * Medium / Hard



***



_As a developer, I want an object representing representing each user to exist in the database so that I can access and show user profile data. _

Discussion
* Technical approach:
    * Make an object for each user on signup
    * Store that in database
* Estimate: 
    * Low



***


_As a developer, I want to make an API call to Cordova to ascertain my phones GeoCode location to provide Google Maps and NOAA with correct location data._ 


Discussion
* Technical approach:
    * API queries to Cordova / relevant API that gives us back lat / long of our phone.
* Estimate: 
    * Hard


***



## Stretch Goal:

_As a user, I want to be able to add friends to the app so that I can connect with people whom I’ve met at various meetups._ 


Discussion
* Technical approach:
    * Groups
    * Every name has a checkbox next to each name and add that to a user database describing friends. 
    * Picking friends could change color on app
* Estimate: 
    * Hard