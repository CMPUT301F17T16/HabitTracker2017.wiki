# Profile
| **Use Case Name**|CreateUser|
|---|---|
| **Actors**|User(primary)|
| **Goal**|Give user the opportunity to create a user ID for the app if they don't already have one|
| **Triggers**|User opens the app|
| **Precondition**|User has not logged in to the app|
| **Post condition**|Logged in to the app with an unique user ID|
| **Flow:**||
| 1.|User submits an user ID|
| 2.|System shows whether or not the ID is taken|
| 3.|User logged into the app with unique user ID|
| **Exceptions**||
| 3.1|User unable to login to the app|
| 3.1.1|System shows wrong user ID and prompts user to try again|
| **User Story Addressed**|US 03.01.01|