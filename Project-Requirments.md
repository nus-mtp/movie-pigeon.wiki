#Introduction
People nowadays love to watch movie. However, ordinary people may not have enough information about the casts or directors’ style to make an informed choice. Movie scales provided by many websites such as IMDb, Rotten Tomatoes are available, but they cannot be sure which one of them best represents their watching style. 

We aim to solve this problem by developing an android/ web application where users can view most movie ratings from various movie websites. By providing their own ratings (user input), we will analyse the similarity between users’ input and existing ratings to create an individualised rating reference. Every existing ratings will be assigned a weight based on user input and any new movie’s potential ratings will be calculated using this weight, thereby recommending the user which is the best high rating movie according to their watching style.

#Functional Requirements
##Account related:
- As a new user, I want to create an account so that I can log into the app. <br/>
- As a registered user, I want to pull rating data from third party websites to enable the app to recommend movies to me.<br/>
- As a user, I want to edit my name/password so that I can update my account information.<br/>
- As a user, I want to keep my account logged in so that I don’t need to log in every time when launching the app.<br/>
- As a user, I want to log out so that I can switch to another account.<br/>
- As a user, I want to find out my password so that I can log in if I forgot my password.<br/>

##Movie related:
- As a user, I want to view the most popular movies from movie rating websites so that I can follow the trend of popular -movies.<br/>
- As a user, I want to rate the movies that I have watched so that I can build my own scale of movie.<br/>
- As a user, I want to view my rating history so that I can edit my ratings.<br/>
- As a user, I want to delete/edit my rating so that I can update my rating information.<br/>
- As a user, I want to bookmark some movies so that I can get back to them in a later time.<br/>
- As a user, I want to search a particular movie so that I can view the details of it and rate it.<br/>
- As a user, I want to have some recommended movies which I may like so that I can watch them when I am free.<br/>
- As a user, I want to view the current showing movie and their expected satisfaction for me so that I can decide which movie to watch with no prior knowledge about the movie.<br/>
- As a user, I want to select a specific cinema in Singapore and view the Now Showing movies so that I can have a reference of what to watch in that cinema.<br/>
- As a user, I want to share my rating scales so that I can share my preference with other accounts/friends.<br/>

##Setting related:
- As a user, I want to check if there is update version of the app so that I can download and install the new version.<br/>
- As a user, I want to clear the local cache so that I can free up some space.<br/>

#Non-Functional Requirements 
- The app should provide different themes for user to use. (eg.dark/light).<br/>
- The app should have low response time(<3000ms) for searching a movie.<br/>
- The app should be able to run on different versions of Android OS.<br/>
- The app should have a flexible UI to fit all types of screen resolution.<br/>
- The app should save users' ratings in the cloud, so that the users can synchronize their movie ratings on different Android devices.<br/>