# Offline Behavior
| Use Case Name|OfflineHabitEvent|
|---|---|
| **Actors**|User(primary)|
| **Goal**|User is able to add, edit, or delete a habit event while offline and synchronize once there is connectivity|
| **Triggers**|User edits habit event when there is no connection|
| **Precondition**|User is offline|
| **Post condition**|Any changes made is synchronized when user gets internet connection|
| **Flow:**||
| 1.|User selects a habit to add to history or a habit event to edit or delete|
| 2.|System saves the changes locally|
| 3.|User goes online|
| 4.|System synchronizes the changes|
| **Exceptions**||
| 2.1|System unable to save the changes locally|
| 2.1.1|System shows error message unable to save|
| 4.1|System unable to synchronize the changes|
| 4.1.1|System shows synchronize failed|
| **User Story Addressed**|US 07.01.01|