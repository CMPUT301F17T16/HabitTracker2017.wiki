# Habit Events
## Use Case 5
| Name | viewHabitEvent |
|---|---|
| **Actors** | User(primary)|
| **Goal** | User checks the status and information of a habit that has passed|
| **Triggers** | User selects the habit from the habit history list|
| **Precondition** | Habit already exists and has passed completed or uncompleted|
| **Post condition** | Habit is no longer displayed if deleted|
| **Flow:** ||
| 1. | User selects the habit from the list in habit history|
| 2. | System shows habit name|
| 3. | System shows date completed|
| 4. | System shows whether the habit was completed or incompleted|
| 5. | System shows image attached to that event|
| 6. | System shows comments on the event|
| 7. | System shows location of the habit |
| 8. | User edits the details of the habit event |
| 9. | System shows the changes in list of My History |
| **Exceptions**| |
| 5.1 | No image to display |   
| 5.1.1 | Image field is left empty and other details takes up that space|
| 7.1 | No location to display   |
| 7.1.1 | Location field left empty and other details take up the space|
| 8.1 | User chooses to delete the habit event|
| 8.1.1 | System does not display the habit in list and deletes all data in that event|
| **User Stories Addressed** |US 02.04.01|
|| US 02.05.01|
|| US 02.06.01|


## Use Case 8
| Name | completeHabitEvent|
|---|---|
| **Actors** | User(primary)|
| **Goal** | User checks information of the habit and completes it|
| **Triggers** | User selects the habit from today's habits list|
| **Precondition** | Habit already exists and is scheduled for today|
| **Post condition** | If habit is completed it is deleted from today's habits and moved to habit events|
| **Flow:**| |
| 1. | User selects the habit from the list in today's habits|
| 2. | System shows name of event|
| 3. | User adds a picture to the event|
| 4. | User includes or doesn’t include the location of event|
| 5. | User writes comments about the event|
| 6. | User posts the event|
| 7. | System removes habit from todays habits and adds habit event to habit history|
| **Exceptions** | |
| 3.1 | User leaves picture field empty |
| 3.1.1 | System leaves that field empty and displays no image|
| 3.2 | User adds a picture greater than 65536 bytes |
| 3.2.1| System displays picture size exceeds allowed storage size|
| 5.1  | User leaves comment field empty |
| 5.1.1 | System does not complete posting and prompts user to input a comment|
| 5.2 | User comments more than 20 characters|
| 5.2.1 | System restrict user input beyond allowed length|
| **User Stories Addressed** |US 02.01.01|
|| US 02.02.01|
|| US 02.03.01|
|| US 02.07.01|
||US 06.01.01|

