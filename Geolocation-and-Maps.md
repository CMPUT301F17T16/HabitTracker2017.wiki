# Geolocation and Maps
> US 06.01.01 (As a participant, I want to optionally attach my current location to a habit event.) please refer to [completeHabitEvent](https://github.com/CMPUT301F17T16/HabitTracker2017/wiki/Habit-Events)

***

|Use Case Name |MyHabitEventMap|
|---|---|
| **Actors** | User(primary)|
| **Goal** |Display user's habit events on the map|
| **Triggers** | User selects map|
| **Precondition** | There are past habits from the user|
| **Post condition** | Display map and locations of habits|
| **Flow:** | |
| 1. | User selects filtering option in habit history|
| 2. | User selects map icon in habit history|
| 3. |System shows pins of filtered completed habits on map|
| 4.|System highlights habit events that is within 5km of user's current location|
| **Exceptions**| |
| 1.1|User did not use filter option|
| 1.1.1|System display pins of every habit event on map|
| 2.1 | System can not get location|
| 2.1.1 | System reminds user to turn on GPS locating|
| 2.2|There is no habit event to show|
| 2.2.1|System shows only the map centered to you without any pins|
| **User stories addressed**|US 06.02.01|
| |US 06.04.01|

***

|Use Case Name |FolloweeHabitEventMap|
|---|---|
| **Actors** | User(primary)|
| **Goal** |Display followee's habit events on the map|
| **Triggers** | User selects map|
| **Precondition** | There are past habits from user's followee|
| **Post condition** | Display map and locations of habits|
| **Flow:** | |
| 1. | User selects map icon in other's activity|
| 2. |System shows pins of followee's recent habits events on map|
| 3.|System highlights followee's habit events that is within 5km of user's current location|
| **Exceptions**| |
| 2.1|User does not follow anyone|
| 2.1.1|System will not show pins of habit event on map|
| 2.2 | System can not get location|
| 2.2.1 | System reminds user to turn on GPS locating|
| 2.3|There is no followee's recent habit event to show|
| 2.3.1|System shows only the map centered to you without any pins|
| **User stories addressed**|US 06.03.01|
| |US 06.04.01|