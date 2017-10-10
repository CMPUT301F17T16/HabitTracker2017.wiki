## System
1. A user should be able to select a username for identification
## Habits
1. A user should be able to create a new habit type.
    1. needs a title
        1. 20 character limit
    1. can have a reasoning for the habit
        1. 30 character limit
    1. needs a date to Start following that habit
    1. needs a date to End following that habit
    1. needs a schedule for the user to follow
        1. Schedules should be daily, weekly or monthly
        1. For weekly habits, the user has the option to pick specific days of a week to follow the habit
        1. For monthly habits, the user has the option to pick specific days of a month to follow the habit
    1. Can choose if this habit can be seen by followers
1. A user should be able to edit any existing habit type to change:
    1. Schedule
    1. Reasoning
    1. Title
1. A user should be able to look at a habit’s details
    1. (information from 1a-1e)
1. A user should be able to delete a habit type
    1. All attached habit events will be deleted; this will require secondary confirmation from the user. 
## Habit Events
1. A user should be able to create a new habit event, for an existing habit type
    1. Confirms the completion of a habit on the current day
    1. Can have a comment for the event
        1. 20 char limit
    1. Can have a photograph to commemorate the event
        1. Under 65536 bytes
    1. Can attach the users current location 
1. A user should be able to delete a habit event 
1. A user should be able to see habits that they need to do today
1. A user should be able to see the history of their habit events in reverse chronological order
    1. History can be filtered by habit type
        1. Multiple habit types can be selected for the filter
    1. A user should be able to search history based on comment text 
    1. A user should be able to view a map of previous habit events in the current search
## Following
1. A user should be able to follow other users 
    1. Allows the following user to see all followed users’ habits
    1. Allows the following user to see most recent habit events for each habit of the followed users’
1. A user should be able to see followed users’ habit statuses 
    1. Ordered by participant then habit title
1. A user should be able to accept or decline other users from following them
1. A user should be able to see a map of habit events for followed user
1. A user should be able to filter the map of their habits by followed habits that are within a specific radius.
## Offline Use
1. A user should be able to use the app offline.
    1. The app should sync with the server when next online
    1. The user will not be able access any followed users’ information
    1. The user will not be able to request information from any user.