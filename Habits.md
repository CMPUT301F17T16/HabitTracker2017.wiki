# Habits
| US 01.01.01||
|---|---|
| Name| createHabit |
| Actors | User(primary)|
| Goal | User creates a new Habit they want to keep track of|
| Triggers | User selects the floating action button to create|
|Precondition | User knows the details of the habit they want to create
|Post condition | Habit is saved and is listed in manage habits (and today's habit if it starts today) Name, start date mandatory|
|Flow:||
| 1. | User selects the floating action button to create a habit|
| 2. | User inputs name of habit|
| 3. | User inputs start date|
| 4. | User inputs schedule|
| 5. | User inputs details/reason|
| 6. | User selects Create and the information is saved|
| 7. | System shows habit in lists of manage habits and if needed today’s habits|
|Exceptions||
| 6. | User leaves name, start date, schedule, reason empty|
| 6.1 | System does not create the habit and displays an error message|
| 6.2 | System returns to 2|
| Qualities||
| Constraints||
| Includes||
| Extends||
| Related Artifacts|US 01.02.01|
| Notes||
| Open Issues||
| Test Source||