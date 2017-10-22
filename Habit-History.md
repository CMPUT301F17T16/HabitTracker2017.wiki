# Habit History
### missing US 04.02.01
## Use Case 4
|User Stories addressed|US 04.03.01|
|---|---|
| **Name** | searchMyHistory|
| **Actors** | User(primary)|
| **Goal** | User looks up a habit they did in the past|
| **Triggers** | User selects search bar in habit history|
| **Precondition** | Habit already exists and has passed|
| **Post condition** | Show habit event|
| **Flow:** ||
| 1. |User selects the habit history tab|
| 2. |Inputs keywords in search bar|
| 3. |System displays a list of habits containing that keyword|
| **Exceptions** ||
| 2. | User leaves search field empty |
| 2.1 | System errors and asks for search terms |

## Use Case 6
|User Stories addressed|US 04.01.01|
|---|---|
| **Name** | viewHabitHistory |
| **Actors** | User(primary) |
| **Goal** | System shows list of habits that have passed |
| **Triggers** | User selects the the habit history tab|
| **Precondition** | Habit already exists and has passed|
| **Post condition** | Show list of Habit History|
| **Flow:** ||
| 1. | User selects the habit history tab |
| 2. | System displays list of habit events with details name, date completed and completed or not in reverse chronological order |
| **Exceptions**| |
| 2. | No habits to display |
| 2.1 | System shows an empty screen with light text “no habit events to display” |