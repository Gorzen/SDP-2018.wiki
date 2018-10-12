# Welcome to the StudyUp wiki!

Here you can find a lot of information about our app, how it works, what we took care of, and more!

## What is StudyUp
StudyUp is a real life game made for EPFL's students, that rewards studious ones by leveling them up when going to their courses, answering course material related questions and finishing other quests. The application while detect when you're where you should be and update your xp accordingly.
## Cloud data storage
### What we use
To save data on the web, we use Firebase's _Cloud Firestore_ service along with _Firebase Authentication_ to both retrieve data efficiently and in a secure way.
### Why this and not another service
The more straightforward solution would be to use Firebase's _Realtime Database_ with JSON objects, but that would not be efficient because in JSON we can't access a field of an object without retrieving all the object at first. In other words,to avoid downloading all users' info to have the info of the intended user, we would have to structure the database with all users at the root as individual objects which wouldn't scale well as the number of user increase and would considerably increase the number of objects we have to check for every query of the database.
So _Cloud Firestore_ to the rescue! It has a dynamic data structure that provide the possibility to access internal fields without downloading all the object, so we can well structure the data while having great performance. The problem is that if a malicious user manage to get the app code that he can modify as he wants, he could change his sciper and access other players' data. That's why we use _Firebase Authentication_ using the unique session's token received by tequila to secure the queries made to the database.
### How does it work
When the user login, he sends the token made by _Tequila_ to the _Firebase Authenticate_ service. Then before each request of the corresponding sciper, a comparison will be made between the given token and the last token generated when login with this account. The token is unique and can't be reproduce. Furthermore the comparison is made in back-end automatically by the _Firebase Authenticate_ and therefore the user as no control on it. This prevent a user to impersonate another user, and thus secures that queries to the database.
The choice is that this is invisible to the user, so no display is shown on success of this service.