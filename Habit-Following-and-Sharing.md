# Habit Following and Sharing
# Use Case 9
| Use Case Name | viewFriendsActivity |
|---|---|
| **Actors** | User(primary) | 
| **Goal** | User checks habits and habit events of friends |
| T**riggers** | User selects the friends activity tab |
| **Precondition** | User has friends and those friends have habits|
| **Post condition** | Shows list of friends and habits|
| **Flow:** | |
| 1. | User selects the friends activity tab|
| 2. | System lists friends|
| 3. | System lists habits of these friends under their name|
| **Exceptions** | |
| 2.1 | User has no friends  |
| 2.1.1 | System shows an empty screen, light text “no friends to show activity of”|
| 3.1 | Users friends have no habits   |
| 3.1.1 | System shows list of friends but habits field under friends are empty, light text “no habits to show”|
| **User stories addressed**|US 05.01.01|
|| US 05.03.01|

# Use Case 10
| Name | manageFriends |
|---|---|
| **Actors** | User(primary)|
| **Goal** | User adds and rejects friends |
| **Triggers** | User selects the manage friends tab|
| **Precondition** | User knows the usernames of friends he wants to add|
| **Post condition** | Any friends added get put into friends activity to display habits|
| **Flow:**| |
| 1. | User selects manage friends tab|
| 2. | System shows usernames of other users that want to add this User|
| 3. | User accepts or rejects the request to see his habit|
| 4. | User adds a friend using username|
| 5. | System adds friends to friends activity list|
| **Exceptions**||
| 2.1 | No users want to add this user |
| 2.1.1 | System shows empty list, light text “no friend requests” |
| 4.1 | User leaves username blank|
| 4.1.1 | System does not search up any user and adds no one.Displays text “to add user, input a username”|
| **User stories addressed**|US 05.02.01|