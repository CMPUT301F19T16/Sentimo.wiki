### Sentimo
An application that lets you record moods and follow the recorded moods of your friends.

### User
An individual using the Sentimo app with a user account stored to the Sentimo Firestore database with a username, password, Mood History, most recent Mood Event, and a collection of other Users they Share their Mood Events with.

### Register
To make a new User account for the Sentimo application. 

### Login
To authorize an application to access the mood data of a User by entering a correct username and corresponding password.

### Current User
The User who has been authenticated by Login and is currently using the Sentimo application.

### Firestore Database
A database containing the account and mood information of all Users.



# Mood Related Terminology
---
### Mood Event
A personal recording of a specific emotion experienced by a user with a required date, time, and Emotional State and an optional Reason, Social Situation, Photograph, and Location.

### Mood History
A reverse chronological list of the Mood Events for the current User that displays the date, time, and emotional state.

### Emotional State
An emotion of the User associated with a particular Mood Event and Emoticon. Possible Emotional States are happy, sad, mad, loving, anxious, confident, sleepy, and embarrassed. The chosen emotions are largely based on Robert Plutchik's emotional model (https://upload.wikimedia.org/wikipedia/commons/a/ad/Plutchik_Dyads.svg) with the following correspondence:

Happy: Joy

Sad: Sadness

Mad: Anger

Loving: Trust

Anxious: Fear

Confident: Anticipation

Embarrassed: Surprise

Sleepy was substituted for Disgust as it is likely a more common feeling Users will experience.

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

### Self Mood Map
A map that displays the Locations of all of a User's Mood Events that have a Location.

### Filter
To only display Mood Events with a particular Emotional State, selected by the User, on a User's Mood History.

### Edit
Changing the information of a pre-existing Mood Event in the Firestore Database.

### Delete
Deleting a pre-existing mood event from the Firestore database.


# Social
---
### Friend
A User who has granted another User permission to view their most recent Mood Event.

### Friend Mood History
A reverse chronological view of the most recent Mood Event for each of the Friends of the current User.

### Follow
Add the most recent Mood Event to the Friend Mood History and Friend Mood Map of the current User, with the permission of the followed User.

### Share
Allow another User to Follow the current User's most recent mood event.

### Friend Mood Map
A map that displays the location of Friend Mood Events and the corresponding Friend username for any Followed Friends most recent Mood Events with a Location.


# License
Sentimo uses the MIT License found [here](https://github.com/CMPUT301F19T16/Sentimo/blob/master/LICENSE).

# Competing Products
[Daylio](https://daylio.webflow.io/)

[MoodKit](https://www.thriveport.com/products/moodkit/)

[Worry Watch](https://worrywatch.com/)

