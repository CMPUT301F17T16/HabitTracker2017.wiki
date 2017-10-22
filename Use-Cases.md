# Use Case 1
| Name| createHabit |
|---|---|
| Actors | User(primary)|
| Goal | User creates a new Habit they want to keep track of|
| Triggers | User selects the floating action button to create|
|Precondition | User knows the details of the habit they want to create
|Post condition | Habit is saved and is listed in manage habits (and today's habit if it starts today) Name, start date mandatory|

|Flow:||
|---|---|
| 1. | User selects the floating action button to create a habit|
| 2. | User inputs name of habit|
| 3. | User inputs start date|
| 4. | User inputs schedule|
| 5. | User inputs details/reason|
| 6. | User selects Create and the information is saved|
| 7. | System shows habit in lists of manage habits and if needed today’s habits|

|Exceptions||
|---|---|
| 6. | User leaves name, start date, schedule, reason empty|
| 6.1 | System does not create the habit and displays an error message|
| 6.2 | System returns to 2|

# Use Case 2
| Name | viewHabit |
|---|---|
| Actors | User(primary)|
| Goal | User checks the status and information of their habit|
| Triggers | User selects the habit from manage habits list|
| Precondition | Habit already exists|
| Post condition | Any changes to the habit are saved. If habit is deleted then the habit is removed from the list|

| Flow: | |
|---|---|
| 1. | User selects the habit from the list in manage habits|
| 2. | Popup of habit details over the list in manage habits|
| 3. | User makes a change to name, schedule or reason|
| 4. | User selects delete|
| 5. | User backs out and any changes are made|
| 6. | System shows habit in lists of manage habits|

| Exceptions | |
|---|---|
| 3.  | User leaves a field empty|
| 3.1 | User can not back out and field is highlighted red |
| 6.  | User selects delete in view   |
| 6.1 | System does not display the habit in list and deletes all data in that habit|

# Use Case 3
| Name | viewHabitsList|
|---|---|
| Actors | User(primary)|
| Goal | User sees the list of all habits they have created|
| Triggers | User selects the manage habit tab|
| Precondition | There are habits|
| Post condition | N/A|

| Flow:||
|---|---|
| 1. | User selects the manage habit tab|
| 2. | List of habits shows up|

| Exceptions||
|---|---|
| 2.| No habits to show |  
| 2.1 | System shows an empty screen with light text no habits to show|

# Use Case 4
| Name | searchMyHistory|
|---|---|
| Actors | User(primary)|
| Goal | User looks up a habit they did in the past|
| Triggers | User selects search bar in habit history|
| Precondition | Habit already exists and has passed|
| Post condition | Show habit event|

| Flow: ||
|---|---|
| 1. |User selects the habit history tab|
| 2. |Inputs keywords in search bar|
| 3. |System displays a list of habits containing that keyword|

| Exceptions ||
|---|---|
| 2. | User leaves search field empty |
| 2.1 | System errors and asks for search terms |

# Use Case 5
| Name | viewHabitEvent |
|---|---|
| Actors | User(primary)|
| Goal | User checks the status and information of a habit that has passed|
| Triggers | User selects the habit from the habit history list|
| Precondition | Habit already exists and has passed completed or uncompleted|
| Post condition | Habit is no longer displayed if deleted|

| Flow: ||
|---|---|
| 1. | User selects the habit from the list in habit history|
| 2. | System shows habit name|
| 3. | System shows date completed|
| 4. | System shows whether the habit was completed or incompleted|
| 5. | System shows image attached to that event|
| 6. | System shows comments on the event|
| 7. | System shows location of the habit |
| 8. | User selects to delete the habit event|

| Exceptions| |
|---|---|
| 5. | No image to display |   
| 5.1 | Image field is left empty and other details takes up that space|
| 7. | No location to display   |
| 7.1 | Location field left empty and other details take up the space|

# Use Case 6
| Name | viewHabitHistory |
|---|---|
| Actors | User(primary) |
| Goal | System shows list of habits that have passed |
| Triggers | User selects the the habit history tab|
| Precondition | Habit already exists and has passed|
| Post condition | Show list of Habit History|

| Flow: ||
|---|---|
| 1. | User selects the habit history tab |
| 2. | System displays list of habit events with details name, date completed and completed or not |

| Exceptions| |
|---|---|
| 2. | No habits to display |
| 2.1 | System shows an empty screen with light text “no habit events to display” |

# Use Case 7
| Name | viewTodaysHabits|
|---|---|
| Actors | User(primary)|
| Goal | User checks the habits that they have to complete today|
| Triggers | User selects the today's habit tab|
| Precondition | There are habits that need to be completed today|
| Post condition | Show list of Today's habits|

| Flow:||
|---|---|
| 1. | User selects the today's habit tab|
| 2. | System displays list of habits that need to be completed today|
| 3. | User selects a habit and goes into completeHabit|

|Exceptions| |
|---|---|
| 2. | No habits to display|   
| 2.1 | System displays an empty list and light text “no more habits to complete today” |

# Use Case 8
| Name | completeHabitEvent|
|---|---|
| Actors | User(primary)|
| Goal | User checks information of the habit and completes it|
| Triggers | User selects the habit from today's habits list|
| Precondition | Habit already exists and is scheduled for today|
| Post condition | If habit is completed it is deleted from today's habits and moved to habit events|

| Flow:| |
|---|---|
| 1. | User selects the habit from the list in today's habits|
| 2. | System shows name of event|
| 3. | User adds a picture to the event|
| 4. | User includes or doesn’t location of event|
| 5. | User writes comments about the event|
| 6. | User posts the event|
| 7. | System removes habit from todays habits and adds habit event to habit history|

| Exceptions | |
|---|---|
| 3. | User leaves picture field empty |
| 3.1 | System leaves that field empty and displays no image|
| 4.  | User leaves comment field empty |
| 4.1 | System does not complete posting and prompts user to input a comment|

# Use Case 9
| Name | viewFriendsActivity |
|---|---|
| Actors | User(primary) | 
| Goal | User checks habits and habit events of friends |
| Triggers | User selects the friends activity tab |
| Precondition | User has friends and those friends have habits|
| Post condition | Shows list of friends and habits|

| Flow: | |
|---|---|
| 1. | User selects the friends activity tab|
| 2. | System lists friends|
| 3. | System lists habits of these friends under their name|

| Exceptions | |
|---|---|
| 2. | User has no friends  |
| 2.1 | System shows an empty screen, light text “no friends to show activity of”|
| 3. | Users friends have no habits   |
| 3.1 | System shows list of friends but habits field under friends are empty, light text “no habits to show”|

# Use Case 10
| Name | manageFriends |
|---|---|
| Actors | User(primary)|
| Goal | User adds and rejects friends |
| Triggers | User selects the manage friends tab|
| Precondition | User knows the usernames of friends he wants to add|
| Post condition | Any friends added get put into friends activity to display habits|

| Flow:| |
|---|---|
| 1. | User selects manage friends tab|
| 2. | System shows usernames of other users that want to add this User|
| 3. | User accepts or rejects the request to see his habit|
| 4. | User adds a friend using username|
| 5. | System adds friends to friends activity list|

| Exceptions||
|---|---|
| 2. | No users want to add this user |
| 2.1 | System shows empty list, light text “no friend requests” |
| 4. | User leaves username blank|
| 4.1 | System does not search up any user and adds no one.Displays text “to add user, input a username”|

# Use Case 11
|Name | viewHabitMap|
|---|---|
| Actors | User(primary)|
| Goal | User checks map to see locations of habits from him and friends|
| Triggers | User selects map|
| Precondition | There are past habits from him and/or friends|
| Post condition | Display map and locations of habits|

| Flow: | |
|---|---|
| 1. | User selects map icon|
| 2. | System shows map centered on your location|
| 3. | System shows pins of your completed habits|
| 4. | System shows pins of your friends completed habits| 
| 5. | System shows habit events in a 5km radius of you|

| Exceptions| |
|---|---|
| 2. | System can not get location|
| 2.1 | System reminds user to turn on GPS locating|
Shows last position recorded   
If no last position then display Edmonton as default?
