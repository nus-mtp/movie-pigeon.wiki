## Usability Heuristics Evaluation On Movie Pigeon
#### For pictures and screens, please refer to:
https://docs.google.com/document/d/1Q8IgkUVHPwP5_uvjlJBpNCb6z1I-lhM8FIZOv-ql-x0/edit?usp=sharing

### 1.	Visibility of system status
The device should keep the user informed about all the processes and state changes through feedback and in a reasonable time.
One feature of the Movie pigeon feedback system that complies with this heuristics is the use of toast message(see Fig 1) to display the result of the action. For each action including rating, searching, bookmarking and other function, the status of the action, whether it is successful or not, will alert the user through the pop-up of the toast message. User also knows about which section(home, cinema or me) the user is currently at. There is also indication of search input entered by the user on the top bar of the search result to notify the user. These actions are all completed in reasonable time and users are able to view the results of the action shortly.

However, it is important to point out that there is no display of user information. User is not able to know the account status(i.e. email and username) in the app. Furthermore, in setting page, the edit text box should not be shown until user choose what to change(see Fig 2). A point to note is that there is significant delay in toast status response when there is high clicking frequency.

### 2.	Match between system and the real world
The device should speak the users' language instead of system-oriented concepts and technicalities. The device should follow the real world conventions and display the information in a logical and natural order.

Overall, there is a strong match between the system and the real world within the app. On the one hand, the language used is most natural and conventional, and operations that can be performed are logical. The feedback message is written in verbal language without any technical jargons which make it easy to read and understand. On the other hand, the use of language may not be friendly to non-English speaking users as the app is only limited in English. Regarding the language use in the toast message, except when there is a change in password / username, the message "operation successful" is generally vague and a refined toast message should be included.(see Fig 3)

### 3.	User control and freedom
The device should allow the user to undo and redo his actions, and provide clearly pointed "emergency exits” to leave unwanted states. These options should be preferably through a physical button or similar.

Users often choose system functions by mistake and will need a clearly marked "emergency exit" to leave the unwanted state without having to go through an extended dialogue. User is able to unbookmark, or edit rating of a movie but there is no redo function provided for the actions in the app. There is also reasonable 'back' buttons placed in the appropriate views(see Fig 4) to allow user to exit from the current page. For example, when the accidentally input the wrong search string for movie title, a back button is provided for user to quickly escape to the starting search page. 

### 4.	Consistency and standards
The device should follow the established conventions, on condition that the user should be able to do things in a familiar, standard and consistent way.

Overall,  the app follows android design pattern in all views, an android user should know how to use and follows a similar style as compared to the market movie app. User is able to search by typing, viewing the results by clicking, and switching views by clicking tabs just like how most movie apps do. There are still a lot of areas for improvement regarding this heuristics. For example, there should include confirmation request for critical actions like editing password. Current password should also be required to edit the password. Meanwhile, typing passwords are not in concealed form. Changing username and password together in the same section is not natural and it is more appropriate to have two split buttons for them. There is also inconsistency in the app. Sign-in page and setting page have Back button while others using back arrow at the top left corner.(see Fig 5) Toast message should be based on replacing instead of stacking up to prevent overloaded messages from delaying the app.

### 5.	Error prevention
The device should hide or deactivate unavailable functionalities, warn users about critical actions and provide access to additional information.

It is important to note that this app is not well enough in this heuristics as there is lack of relevant error prevention measures. On the one hand, if there is no internet connection available, toast message will be shown to notify the user to check internet connection on their device. On the other hand, there are several areas where an error prevention measure is required. In the cinema page, child spinner for specific cinema will be invisible if currently its parent spinner is selected. There is no error prevention using confirmation request for password changes. It would be very dangerous if the user mis-clicked. If a user owns several accounts, he probably won't remember the passwords. The entering of password should be hidden and there should provide a way to show password to prevent error. Multiple quick succession of clicks is not disabled as this may result in error. Regarding the error message, unacceptable format of user input will notify the user, but without any suggestion for improvement.(see Fig 6) 

### 6.	Minimize the user's memory load
The device should offer visible objects, actions and options in order to prevent users to memorize information from one part of the dialogue to another.

Generally, the features of the app follow the guideline of this heuristics by providing convenient functions for user to use. Rating and bookmark history can help user to track things they have done, so they do not have to memorize these as time goes along. Search result page displays the search keywords at the top of the search result.(see Fig 7) User does not need to remember what has been input to search but to directly check the status bar in the result page for the search keywords. This is very useful when there is a need to change the search keywords. Auto login for the second time onwards if user has already logged in. User does not need to remember the email account and password and enter the credentials each time they launch the app. However, there are some drawbacks in the app. There is no display of user account information, including email and username, 

### 7.	Customization and shortcuts
The device should provide basic and advanced configuration options, allow definition and customization of (or to provide) shortcuts to frequent actions.

There are some predefined shortcut functions available in the app. For example, shortcuts to recent rated movies and bookmarked movies are provided as “my ratings” and “my bookmarks” in the “me” section.(see Fig 8) But no other customization option is available in the app. There is lack of relevant system and environment setting (e.g. load poster only on WiFi and clear cache). A push notification and banner in the phone may be good for user to directly launch the app and access our content.

### 8.	Efficiency of use and performance
The device should be able to load and display the required information in a reasonable time and minimize the required steps to perform a task. Animations and transitions should be displayed smoothly

By assessing this heuristic, it is able to know about the performance of the app. Firstly, the responses of most of requests are immediate and search needs a longer reasonable time. Bookmark and rating options both require one click only which is efficient. There is also animation when a button is clicked. On contrary, selecting cinemas needs a bit more clicks to view the full schedule in that cinema. There is a delay in showing the search page due to the backend request, a better solution is to open a white page while backend is sending the request then load the content into the page when data is ready.  In addition, search time goes longer when number of results goes up and removing substring search is a better idea of minimising such delay. Including autocomplete and search history will also minimise the search input and improve the overall efficiency. There is also animation lag when multiple actions are done repeatedly. There are also other areas of improvements for reducing the steps. For example, search button can be replaced by an implicit wait.

### 9.	Aesthetic and minimalist design
The device should avoid displaying unwanted information in a defined context of use

There are some areas for improvements regarding aesthetic design. We try our best not to overwhelm our users with too much information through subpages, expansion of texts, lists and etc but it seems that some changes are still needed. Overall design is too plain and there is a lot of white space left in the app(see Fig 9) which is not aesthetic and inefficient in making use of the app space. Searching logic should be refined to get rid of the substring search since most of the substring match results are tested to be irrelevant and not useful.

### 10. Help users recognize, diagnose, and recover from errors
The device should display error messages in a language familiar to the user, indicating the issue in a precise way and suggesting a constructive solution.

This heuristic is tightly related to the error prevention heuristic. In this app, user is able to reset password if user forgets password through email service. There are messages to show the user what error happens. For example, if there is no internet connection available, the app will ask the user to check internet connection. If no search result, user will be notified and asked to check the search input(see Fig 10). On the other side, regarding the error message, unacceptable format of user input will notify the user, but without any suggestion for improvement. The message should be given in a bigger font in the toast and adjust to different dpi of Android devices. There should be a “do you mean” when user inputs wrong film name due to typo or a suggested movie search input provided. There should also be a feedback on how much rate is given(3 star, 4 star) in the toast instead of just displaying that the rating is successful.

### 11. Help and documentation
The device should provide easy-to-find documentation and help, centered on the user’s current task and indicating concrete steps to follow.

There are no documentation of help available. We could introduce a simple tutorial at the start of the new app. Operations are easily interpreted from the name of the tab or actioncontext.

### 12. Physical interaction and ergonomics
The device should provide physical buttons or similar for main functionalities, located in recognizable positions by the user, which should fit the natural posture of the user’s hands.

There are noticeable tabs at the bottom of the app to switch the context among homepage, cinema page and user setting page. On the top left corner, there is also back button available to go back to previous page. In contrast, important request needs further interaction to confirm by clicking some more buttons. Ratingbar does have button but instead a scale.(see Fig 11) This will submit rating immediately after rating is changed but it does not specify the ratings posted and it is ambiguous that there is no differentiation between a 0-star movie and an unrated movie. No clear button for whole search bar, edit username and password input field. There is no go to the top button available in the app when movie search result goes long and it takes time to scroll up to go back to the first result.
