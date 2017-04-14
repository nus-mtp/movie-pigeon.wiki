# Week 1
### [@Song Zhiwen](https://github.com/zzzzwen):
* Research on reviews of similar movie app(data saved in gdoc).
* Consolidate and write the draft of user requirements.
* Study relevant NodeJs knowledge.

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Consolidate and write the draft of user requirements.

### [@Song Yikun](https://github.com/Shadowsong27):
* Write "Introduction" of this wiki

### [@Guo Mingxuan](https://github.com/Carl26):
* Design user flow diagram

# Week 2
### [@Song Zhiwen](https://github.com/zzzzwen):
* Set up of backend server using Expressjs [commit](https://github.com/nus-mtp/movie-pigeon/commit/def98c585343d103d794b5499216c02b029f540f) and Implement user registration and login function [commit](https://github.com/nus-mtp/movie-pigeon/commit/423587d5b330cff61a1876395f4256069fa2d159).
* Edit user requirements according to the feedback from Prof.

### [@Song Yikun](https://github.com/Shadowsong27):
* Selection of movie database and initial api calling test
* Selection of movie rating websites

### [@Guo Mingxuan](https://github.com/Carl26):
* Design android side architecture and refine user flow diagram
* Design basic user interface
* Basic implementation of android-side login function. [commit](https://github.com/nus-mtp/movie-pigeon/commit/c79281ad8f92260642a8a70a2140e511118311f6)

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Construct prototype of component diagram.

# Week 3
### [@Song Yikun](https://github.com/Shadowsong27):
* [ER diagram](https://drive.google.com/open?id=0B7Mw7ffWGkUpdFVSNUg2bjV0WEU)
* [Architecture diagram](https://drive.google.com/open?id=0B7Mw7ffWGkUpdW00NDJGeno2LWM)

### [@Song Zhiwen](https://github.com/zzzzwen):
* Use OAuth2.0 for authentication. [commit](https://github.com/nus-mtp/movie-pigeon/commit/82267f9624e2b4e11d0a47886d2aadd46177cffa)
* Edit user requirements according to the feedback.
* Update component diagram.

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Improve user flow diagram and design movie page in detail.
* Update component diagram.

### [@Guo Mingxuan](https://github.com/Carl26):
* Refine [user flow diagram](https://drive.google.com/file/d/0B5szIZhbuKHIOEdzdFhCR1QzaXM/view?usp=sharing)

# Week 4
### [@Song Yikun](https://github.com/Shadowsong27):
* Movie data extractor prototype, it will function upon manual execution
* Set up remote database and its user access control

### [@Guo Mingxuan](https://github.com/Carl26):
* Android sign-in and registration prototype. [commit](https://github.com/nus-mtp/movie-pigeon/commit/cad6f51d88960d227995cf57bf81e56d221116ca)

### [@Song Zhiwen](https://github.com/zzzzwen):
* Update component diagrams and user requirement
* Set up Travis CI for backend
* Add relevant ORM model according to ER diagram. [commit](https://github.com/nus-mtp/movie-pigeon-server/pull/26/commits/2f52179bc285ca0eff9116e4c3022295e3b40b01)
* Write test for user model and client model. [commit](https://github.com/nus-mtp/movie-pigeon-server/pull/26/commits/3ee440bdbc10b4615881570329223ae0bb4acbe5)

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Update component diagram.
* Code Android movie list fragment [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/ad399ce706929a55da4872267604667d22be7b1d) and movie detail page fragment [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/c8f0ef95ab51d005e36be9ee9761bea542e85e40).

# Week 5
### [@Song Yikun](https://github.com/Shadowsong27):
* Movie rating extractor for imdb, douban and trakt.tv [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/d1279dfeb306670ef38b07c4f7ee11c5b6c1ebde)
* Logging system setup, initial stage for email logging notification [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/b4f07a3278f5f12bfc7112327102aecbb541df57)
* Set up testing framework, unit testing extractors

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Code Android search page fragment [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/6301fc3f3629661f022ddaa6aac7be5d6d2580c1)
* Code Android Home page activity framework [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/0ff319f285241a9144b22df05e0ca284df76292b)

### [@Song Zhiwen](https://github.com/zzzzwen):
* Set up and deploy backend server to DigitalOcean
* Add feature for rating movies and update ratings, pull request created. [PR](https://github.com/nus-mtp/movie-pigeon-server/pull/30)
* Add feature for edit user's password or username, pull request created. [PR](https://github.com/nus-mtp/movie-pigeon-server/pull/32/files)
* Code style refinement. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/48f40c10fb0e6e131225d1bc9772522106cb2741) and [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/51a03af880a39e4c64cee33716d2d046b6d5baf0)

### [@Guo Mingxuan](https://github.com/Carl26):
* Implemented new user registration. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/237049006e501c4de559c3243b5cb7c06276c4bb)
* Implemented login feature for existing users. [step1](https://github.com/nus-mtp/movie-pigeon-android/commit/f231bb98e136447c072b3048fd1fba8b6d615683) [step2](https://github.com/nus-mtp/movie-pigeon-android/commit/69e51a04e67409d5add77d79d65a6f475134826f) [step3](https://github.com/nus-mtp/movie-pigeon-android/commit/b535bdbb6a2567541ce8adc98fc9d6932aabb964)

# Week 6
### [@Song Yikun](https://github.com/Shadowsong27):
* Major change in extractor structure, less coupling
* Movie data extractor testing done, waiting to be deployed
* Movie rating extractor testing done, waiting to be deployed

### [@Song Zhiwen](https://github.com/zzzzwen):
* Add test for getting movies. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/892e79b83c6008c735733317c1722074d07c1c06)
* Add test for rating movies and update ratings. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/93042b1c36ff68dae771ae5d56f2442a1adc74ae)
* Add test for bookmark controllers. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/c8e25ff99a3ef3f1506029966df58c9f2722abd2)

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Create new start page for Android app, consisting home page and me page.[commit](https://github.com/nus-mtp/movie-pigeon-android/commit/7ff288ec178a6396a037fb26121b17bee07c6b51)
* Add rate, bookmark buttons and public ratings in movie page. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/3bb1c9c923086521edd01281fb853810266d2f47)
* Implement offset and limit in search movie, and scroll down to load more in the movie list.
* Improve usability of UI: add loading image when load a poster.


# Recess Week
### [@Song Yikun](https://github.com/Shadowsong27):
* Movie showing extractor implementation
* (Movie showing extractor testing done, waiting to be deployed)

### [@Song Zhiwen](https://github.com/zzzzwen):
* Read on relevant third party movie websites to extract user ratings
* Read on SSL to create save https connection
* Add api for trakt TV user rating extraction. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/fdfabc4b7116e54215dcd9146afceec894277d0b)
* Add api for reseting passwrod through email. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/b1f4eb1df3a98df04f102f4a8250d362f494d7e8)
* Add backend logging service to automatically send server logs to email and flush the logs everyday. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/56ca26210e53c47fcb26a8d31ef2c8ae8596389f) and [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/60404582689864f49cfc879e541f15e3c963a5e1)

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Redo UI of rating bar and bookmark button according to feedback from prof and teammates.[commit](https://github.com/nus-mtp/movie-pigeon-android/commit/a0c22b5a25ec4a27548f9d5ddb7a68d601ecda3d)
* Add EventBus dependency, to instantly update the data in the local movie list. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/15e9d142658cbe1521660678067a3ec2d2e51f42)
* Update the design of signin page. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/ddbada13a27c034316fb3abec13a8147b953abde)

### [@Guo Mingxuan](https://github.com/Carl26):
* Implemented logout system. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/18c72332f1cd2eeb7acde8ee8f1a212246bdf6f3)
* Implemented change username and change password in me page. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/9ae9457ca935cbc9a186970590f1edf158b675ad)
* Several code refactoring.

# Week 7
### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* PR:[Link](https://github.com/nus-mtp/movie-pigeon-android/pull/6)
* Add Showing Page.
* Set cache on movie posters.
* Add back button on the toolbar.

### [@Song Zhiwen](https://github.com/zzzzwen):
* Add logging via email when error occurs in server. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/69f3696720d3e5d1b253897f231fb465bf94ba20)
* Add api for cinema and now showing movie. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/47113d1f5e5e44e852ee932a2f38d66df2606e95)
* Major code refactoring to remove direct call of orm from controllers.
* Add test cases for edit user credentials. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/2bd985a6c6837502d2db72181e605706c1fae4bf)

### [@Guo Mingxuan](https://github.com/Carl26):
* Refactored sign-in page. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/c1a5014d281d79a866df594ebeb96ff111b03449)

# Week 8
### [@Song Zhiwen](https://github.com/zzzzwen):
* Refine search logic. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/2b66b19f7944cd0e77e2f079fb8b1eda36508cbc)
* Add search for now showing movie. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/58a461b20c061050d3c0d6f791b7f8496191f07c)
* Add test cases. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/80d3fabbd5668ab6dbf49c214b31892fee46266b)

### [@Song Yikun](https://github.com/Shadowsong27):
* code structure refactoring

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* PR:[Link](https://github.com/nus-mtp/movie-pigeon-android/pull/8)
* Add now showing movies on home page.
* Add recommendations on home page.(wait for backend support)
* Fix a display bug.

### [@Guo Mingxuan](https://github.com/Carl26):
* Added reset password function. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/6b2441f529b69f76d6beb619b255c6f0aa197708)
* Added third party sign up support for Traktv. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/a44200a5cdb314e509641de9741439296bec9ecd)

# Week 9
### [@Song Yikun](https://github.com/Shadowsong27):
* code structure refactoring complete
* multi-thread wrapper for movie rating
* bug-fixing for cinema schedule
* recommendation algo design (half prototype, scales done)
* refactoring of matcher module, adding tests to CI
* refactoring of public_data module, adding tests to CI

### [@Song Zhiwen](https://github.com/zzzzwen):
* Add extractor for user ratings from TMDb website. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/e7c95033609d6ae628c78fd505b6c3fa2387e6f5)
* Add test cases. 
* Refine search logic to reduce searching delay from 9s to 1.5s. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/5d4a9fca719062423de1a9805d3c236286da8482)
* Refactor code. [Example commit](https://github.com/nus-mtp/movie-pigeon-server/commit/69688d6c652e5a4c05ea9f4f00247577fc0b6de2)
* Sort movie schedule for frontend use. [commit](https://github.com/nus-mtp/movie-pigeon-server/commit/e9ac09c61532cb479871468e0ae4a20fc37770e1)
* Add LICENSE, update README and package.json

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* PR:[Link](https://github.com/nus-mtp/movie-pigeon-android/pull/12)
* Add schedule page of a selected now showing movie.
* Add more loading dialog where is necessary
* Disable some buttons when http requests are processing.
* Add tests to two activities.
* Fix some bugs.

### [@Guo Mingxuan](https://github.com/Carl26):
* Several UI updates. [forgot password](https://github.com/nus-mtp/movie-pigeon-android/commit/e628779fc4fd14ec189f2f1e842c86225d741525) [registration](https://github.com/nus-mtp/movie-pigeon-android/commit/c5130cdb5db836109330d30adbb7630044420e00) [me page](https://github.com/nus-mtp/movie-pigeon-android/commit/4565ea58e7134bdcc282b12151453d0d147cbb18)
* Settings rework. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/99044d29ff0829391333620776beb50a614873df)
* Added third party sign up support for TMDB. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/67ceb8f10a2332dfc11bdc1bec766dea7ac89254)
* Added some basic UI tests.

# Week 10
### [@Song Yikun](https://github.com/Shadowsong27):
* allow the extraction of cinema coordinates
* remove movies with 'Short' type from database
* optimised cinema schedule logic
* complete recommendation logic

### [@Guo Mingxuan](https://github.com/Carl26):
* Reworked now showing page to cinema page. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/a52e4daf22f9711765813f756eed0023834378b3)
* Added GPS implementation. [commit](https://github.com/nus-mtp/movie-pigeon-android/commit/04837b53f930b592afa64bc0a83adda173adb685)

### [@Song Zhiwen](https://github.com/zzzzwen):
* Start writing report draft
* SUS and think aloud protocol data collection

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Improve UI, and fix a bug in showtime display. [PR](https://github.com/nus-mtp/movie-pigeon-android/pull/16)
* Design new logo.

# Week 11
### [@Song Yikun](https://github.com/Shadowsong27):
* Project pages touch up
* automation script for recommendation

### [@Guo Mingxuan](https://github.com/Carl26):
* Several fixes to GPS performance.
* [PR](https://github.com/nus-mtp/movie-pigeon-android/pull/17)

### [@Song Zhiwen](https://github.com/zzzzwen):
* Add test coverage and write additional test cases to increase test coverage. [commit](https://github.com/nus-mtp/movie-pigeon/commit/37cdbcb571c7e1c208b0f1b8c518b1bfea1f5981)
* Report writing

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Improve UI, add more info in different list views. [PR](https://github.com/nus-mtp/movie-pigeon-android/pull/18)

# Week 12
### [@Song Yikun](https://github.com/Shadowsong27):
* Sparse matrix implemented for recommendation
* new logic for gv, shaw schedules

### [@Song Zhiwen](https://github.com/zzzzwen):
* Change Recommendation logic to have default recommendation. [commit](https://github.com/nus-mtp/movie-pigeon/commit/1423d4296211966a17e5bbbc08b33f997f5d17e5)
* Report writing

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* Design poster for STEPS
* Make promotional video [Youtube Link](https://www.youtube.com/watch?v=ZwJKVqJJMao)

# Week 13
### [@Song Yikun](https://github.com/Shadowsong27):
* report
* final code refactoring
* think aloud interview

### [@Song Zhiwen](https://github.com/zzzzwen):
* Report writing

### [@Sheng Xuan](https://github.com/Sheng-Xuan):
* SUS and think aloud protocol data collection
* Front-end related report
* Edit the promotional video