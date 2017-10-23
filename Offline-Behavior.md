# Offline Behavior
| Use Case Name|OfflineHabitEvent|
|---|---|
| **Actors**|User(primary)|
| **Goal**|User is able to add, edit, or delete a habit event while offline and synchronize once there is connectivity|
| **Triggers**|User edits habit event when there is no connection|
| **Precondition**|There is no internet connection|
| **Post condition**|Any changes made is synchronized when user gets internet connection|
| **Flow:**||
| 1.|User enters no connection zone|
| 2.|User selects a habit to add to history or a habit event to edit or delete|
| 3.|System saves the changes locally|
| 4.|User enters connection zone|
| 5.|System synchronizes the changes|
| **Exceptions**||
| 3.1|System unable to save the changes locally|
| 3.1.1|System shows error message unable to save|
| 5.1|System unable to synchronize the changes|
| 5.1.1|System shows synchronize failed|
| **User Story Addressed**|US 07.01.01|