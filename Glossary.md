### Sentimo
An application that lets you record moods and follow the recorded moods of your friends.

### User
An individual using the Sentimo app.

### Profile
A user account stored to the Sentimo Firestore database with a username and password, and associated personal mood data.

### Register
To make a new Profile for the Sentimo application. 

### Login
To authorize an application to access the user data of a User by entering a correct username and corresponding password.

### Notification
An alert to a User that provides information.



# Mood Related Terminology
---
### Mood Event
A personal recording of a specific mood experienced by a user with a required date, time, Emotional State and an optional Reason, Social Situation, Photograph, and Location.

### Mood History
A reverse chronological order list of the Mood Events for the current logged in Profile that displays the date, time, and emotional state.

### Emotional State
An emotion of the User associated with a particular Mood Event and Emoticon. Possible Emotional States are happy, sad, mad, love, anxious, confident, sleepy, and embarrassed.

### Emoticon
A visual representation of an Emotional State, with a consistent image and color for each Emotional State.

### Social Situation
An optional description of the social conditions relating to a Mood Event. Allowed values are alone, with one other person, with two to several people, or with a crowd.

### Reason
An optional text description of max length 20 characters or 3 words to describe additional information associated with a Mood Event.

### Photograph
An optional picture associated with a Mood Event.

### Location
An optional longitude and latitude associated with a Mood Event.

### Self Map
A map that displays the Locations of all of a User's Mood Events that have a Location.

### Filter
To only display Mood Events with a particular Emotional State, as selected by the User.

### Edit
Changing the information of a pre-existing Mood Event.

### Delete
Deleting a pre-existing mood event from the Sentimo Firestore database.


# Social
---
### Friend
A Profile who has granted another Profile permission to view its most recent Mood Event.

### Friend Mood History
A reverse chronological view of the most recent Mood Event for each of the Friends of the current User.

### Follow
Add the most recent Mood Event to the Friend Mood History and Friend Map of the current User, with the permission of the followed User.

### Share
Allow another User to Follow the current User's most recent mood event.

### Friend Map
A map that displays the location of Friend Mood Events and the corresponding Friend username for any Followed Friends most recent Mood Events with a Location.



