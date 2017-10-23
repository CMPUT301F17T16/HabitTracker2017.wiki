# Habits
## Use Case 1
| Use Case Name| createHabit |
|---|---|
|**Actors** | User(primary)|
| **Goal** | User creates a new Habit they want to keep track of|
| **Triggers** | User selects the floating action button to create|
|**Precondition**| User knows the details of the habit they want to create
|**Post condition** | Habit is saved and is listed in manage habits (and today's habit if it starts today) Name, start date mandatory|
|**Flow:**||
| 1. | User selects the floating action button to create a habit|
| 2. | User inputs name of habit|
| 3. | User inputs start date|
| 4. | User inputs schedule|
| 5. | User inputs details/reason|
| 6. | User selects Create and the information is saved|
| 7. | System shows habit in lists of manage habits and if needed today’s habits|
|**Exceptions**||
| 2.1 | User inputs habit name longer than 20 characters|
| 2.1.1 | System restricts user input beyond 20 characters|
| 5.1 | User inputs habit reason longer than 30 characters|
| 5.1.1 |  System restricts user input beyond 30 characters|
| 6.1 | User leaves name, start date, schedule, reason empty|
| 6.1.1 | System does not create the habit and displays an error message|
| 6.1.2 | System returns to 2|
| **User Stories Addressed** |US 01.01.01|
|| US 01.02.01|
|| US 01.06.01|


## Use Case 2
| Use Case Name|viewHabit|
|---|---|
| **Actors**| User(primary)|
| **Goal** | User checks the status and information of their habit|
| **Triggers** | User selects the habit from manage habits list|
| **Precondition** | Habit already exists|
| **Post condition** | Any changes to the habit are saved. If habit is deleted then the habit is removed from the list|
| **Flow:** | |
| 1. | User selects the habit from the list in manage habits|
| 2. | Popup of habit details over the list in manage habits|
| 3. | User makes a change to name, schedule or reason|
| 4. | User selects delete|
| 5. | User backs out and any changes are made|
| 6. | System shows habit in lists of manage habits|
| **Exceptions** | |
| 3.1  | User leaves a field empty|
| 3.1.1 | User can not back out and field is highlighted red |
| 3.2  | User edit habit name and input more than 20 characters |
| 3.2.1  |System restrict user input beyond allowed length|
| 3.3  |User edit habit reason and input more than 30 characters|
| 3.3.1  |System restrict user input beyond allowed length|
| 6.1  | User selects delete in view   |
| 6.1.1 | System does not display the habit in list and deletes all data in that habit|
| **User Stories Addressed** |US 01.03.01|
|| US 01.04.01|
|| US 01.05.01| 
||US 01.08.01|

## Use Case 3
| Name | viewHabitsList|
|---|---|
| Actors | User(primary)|
| Goal | User sees the list of all habits they have created|
| Triggers | User selects the manage habit tab|
| Precondition | There are habits|
| Post condition | N/A|
| Flow:||
| 1. | User selects the manage habit tab|
| 2. | List of habits shows up|
| Exceptions||
| 2.| No habits to show |  
| 2.1 | System shows an empty screen with light text no habits to show|

## Use Case 7
| **Use Case Name**| viewTodaysHabits|
|---|---|
| **Actors** | User(primary)|
| **Goal** | User checks the habits that they have to complete today|
| **Triggers** | User selects the today's habit tab|
| **Precondition** | There are habits that need to be completed today|
| **Post condition** | Show list of Today's habits|
| **Flow:**||
| 1. | User selects the today's habit tab|
| 2. | System displays list of habits that need to be completed today|
| 3. | User selects a habit and goes into completeHabit|
|**Exceptions**| |
| 2.1 | No habits to display|   
| 2.1.1 | System displays an empty list and light text “no more habits to complete today” |
| **User Stories Addressed** |US 01.07.01|

