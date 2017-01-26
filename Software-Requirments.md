#Functional Requirements
##Account related:
- As a new user, I want to create an account so that I can login to the app. 
- As a registered user, I want to login to relevant third party movie websites so that I can authorise and pull my rating data from those websites to enable the app to recommend movies to me.
- As a user, I want to edit my name/password so that I can update my account information.
- As a user, I want to keep my account logged in so that I don’t need to login every time when launching the app.
- As a user, I want to logout so that I can switch to another account.
- As a user, I want to find out my password so that I can log in if I forgot my password.
- The system should have verification code to prevent robot from trying all password by brute force.
- The system should execute the request to update of user account credentials with authentication and authorisation.
- The system should use salt and hash before storing the user credentials and have a delay on each unauthenticated request to prevent account enumeration.

##Movie related:
- As a user, I want to view the most popular movies from movie rating websites so that I can follow the trend of popular movies.
- As a user, I want to rate the movies that I have watched so that I can build my own scale of movie.
- As a user, I want to view my rating history so that I can edit my ratings.
- As a user, I want to delete/edit my rating so that I can update my rating information.
- The system should update the user's ratings with the authentication and authorisation from user.
- As a user, I want to bookmark some movies so that I can get back to them in a later time.
- As a user, I want to remove the bookmark of a movie so that I can delete it when I'm not interested in it. 
- As a user, I want to view all my bookmarked movies so that I know what movies can be watched next.
- As a user, I want to view the details of movies when I click into the page of the movie.
- As a user, I want to search for a particular movie so that I can get into the page of the movie.
- As a user, I want to have some recommended movies which I may like so that I can watch them when I am free.
- As a user, I want to view the current showing movie and their expected satisfaction for me so that I can decide which movie to watch with no prior knowledge about the movie.
- As a user, I want to select a specific cinema in Singapore and view the 'Now Showing' movies so that I can have a reference of what to watch in that cinema.
- The system should check the validity of movies info and user ratings to prevent any malicious injection of data.

##Setting related:
- As a user, I want to check if there is update version of the app so that I can download and install the new version.
- As a user, I want to clear the local cache so that I can free up some space.
- As a user, I want to have different coloured theme(eg.dark/light) so that I can use different theme in different situation.
- As a user, I want to have my data and ratings stored in the cloud so that I can synchronise my movie ratings on different Android devices.
- The system should check standard headers to verify the request is same origin and check CSRF token to prevent CSRF attack.
- The system should be able to resend request when calling of API fails or server is down.

#Non-Functional Requirements 
- The app should have low response time(<3000ms) for searching a movie.
- The app should be able to run on Android OS for versions not earlier than KitKat 19.
- The app should have a UI to fit the fixed screen resolution of 480x800 hdpi.
- The app should not occupy more than 100Mb of RAM when running on large data size.
- The algorithm should be iable to calculate the recommended movies in a relative short time when the data size grows big(>1GB).
- The app should update the information of movies in cinema for every hour.
- The server should able to handle at least 1000 user requests simultaneously when user size grows large.


#Abuser stories and Misuse cases
- As a hacker, I want to login to other's account by trying all possible passwords so that I can steal the information.
- As a hacker, I want to edit the user's name/password without logging in into the server.
- As a hacker, I want to edit the user's ratings by sending fake request to the server.
- As a hacker, I want to perform unexpected transactions on the server with CSRF attack.
- As a hacker, I want to steal the database data through account enumeration attack.
- As a hacker, I want to break the server by spamming the server with many requests and data.