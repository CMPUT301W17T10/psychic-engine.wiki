

https://youtu.be/MPyyO0JlZvE




Here is the procedure that was followed in the video to demonstrate all the functionalities that were required <br>

A clean elastic server is assumed and lower case spelling is required. Upon successful execution of manipulation of the mood event or participant (following/follower), display in RESTclient the results. Also including the clean reset prior, after the reset, a participant named "someone" and "random" will have mood events with locations stored (at least 1 mood event with no location). Ensure these locations are nearby with the emulator GPS settings. We have another participant named "yourex" that is already requesting you to follow. "yourex" will have mood events as well (some with locations and some without), with some reasons.

### HOW TO CHECK OFFLINE BEHAVIOR

## Requirements: <br>
Clean Server: <br>
TO RESET
You need to have two RESTclients opened. Both are on the 'POST' option <br>
First RESTclient has the URL with http://cmput301.softwareprocess.es:8080/cmput301w17t10/moodevent/_search <br>
<br>
Text Body should have the query: <br> <br>
# {"query":{"match": {"moodOwner":"alex"}}} <br>
<br>
Second RESTclient has the URL with http://cmput301.softwareprocess.es:8080/cmput301w17t10/participant/_search <br>

Text Body should have the query: <br><br>
# {"query":{"match": {"login":"alex"}}}

Steps:
1. Upon deactivating your data connection in your emulator (after logging in), send request for participant and moodevent windows to show that: <br> a. "alex" is stored with no mood events <br> b. there are no mood events with "alex" as the owner <br><br>
2. Add all of your mood events locally <br><br>
3. Send request again for participant and moodevent. Show the same conditions <br><br>
4. Activate data connection again <br><br>
5. Note that it is syncing to the server and send requests again. Show that: <br>
a. Participant has stored mood events under the participant search<br>
b. Mood events with the mood owner of "alex" are stored as well<br><br>
6. Dont touch anything else after and continue <br><br>

### MAIN PROCEDURES -----------------------------------------------------
### 1. Attempt to sign up as "alex" <br>
_**Result**:
<br>
Creates a new account in the server and directs participant into their feed._ <br>

### 2. Go back to the login screen and attempt to signup as "alex" again <br>
_**Result**:
<br>
Prompted that the name is taken._ <br>
_**Satisfy**:
<br>
US 03.01.01 As a user, I want a profile with a unique username._ <br>

### (Transitional) 3. Login as "alex"

### (TURN OFF DATA ON EMULATOR) <br>

### 4. Attempt to create the mood event without a mood by leaving the mood state empty.
_**Result**:
<br>
Prompted that a mood needs to be given._ <br>
_**Satisfy**: <br>
US 01.01.01 As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation._ <br>

### 5. Set the mood event to be a "Sad", with a setting as "Alone", with a trigger as "a a a a", no location and no picture. Then set trigger as "lonely" and create.
_**Result**:
<br>
First causes trigger exception. After changing, successful creation of mood event in the participant "alex". Mood event is set as most recent and displayed on the main profile screen with a blue background color and a pre-set picture if not given, as well as other details. Participant updated and mood event added into elastic server._ <br>
_**Satisfy**: <br>
US 02.01.01 As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words). <br>
<br>
US 02.04.01 As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd. <br>
<br>
US 01.02.01 As a participant, I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise._ <br>
<br>
US 01.03.01
As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view.<br>
<br>
US 02.01.01
As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words).
<br>
### 6. Click on the mood event shown on the "My Profile" page

_**Result**:
<br>
View mood event details._ <br>
_**Satisfy**:
<br>
US 01.04.01 As a participant, I want to view a given mood event and all its available details._ <br>
<br>

### 7. Go back and press "Edit", then change mood to "Happy", setting to "One Other" and browse for a picture to include and finalize edit.
_**Result**:
<br>
Mood event is edited to new properties._ <br>
<br>
_**Satisfy**:
<br>
US 01.05.01 As a participant, I want to edit the details of a given mood event of mine._ <br>

_US 02.02.01 As a participant, I want to express the reason why for a mood event using a photograph._ <br>

### 8. Show on RESTClient that none of these are stored but locally they are. <br>
### (TURN ON DATA ON EMULATOR) <br>
Show on RESTClient that all moodevents have been stored (current). <br>
_**Satisfy**:
<br>
US 07.01.01 As a participant, I want to add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity._ <br>

### 9. Add 2 mood events with "Happy" and trigger as "lonely" (one with location) and 2 mood events with "Anger" (one with location) and trigger as "301". Add one random mood event of any kind with over sized picture (exceeding limit). Limit was set to be 65536 bytes. Open history tab and long clicked the random mood event and proposed to delete.
_**Result**:
<br>
Photo size too big notification, no picture set for that mood event. Long clicked the random mood event and deleted it._ <br>
_**Satisfy**:
<br>
US 02.03.01 As a system administrator, I want the storage for each photographic image to be under 65536 bytes. <br> <br>
US 01.06.01
As a participant, I want to delete a given mood event of mine._ <br>

### 10. Navigate to history tab and create combinations of filters using the mood events above (filter by mood with happy or sad, filter with reason "lonely", filter by "week", etc.). Set "Most Recent" to sort entire list. 
_**Results**:
<br>
Shows all the mood events stored for the user._ <br>
_**Satisfy**:
<br>
US 04.01.01 As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first)._ <br>

_US 04.02.01 As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week._ <br>

_US 04.03.01 As a participant, I want to filter my mood history list to show only mood events with a particular emotional state._ <br>

_US 04.04.01 As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word._<br>

### 11. Navigate to pending requests, notice "someone" has requested to follow you. Accept the request and navigate to "Followers" page. Note "someone" is following you right now. View "My Feed" to display the most recent mood events of "someone". <br>
_**Result**:_ <br>
"alex" has a follower named "someone". "someone" has a following named "alex"
_**Satisfy**:_ <br>
_US 05.01.01
As a participant, I want to ask another participant to follow their most recent mood event._<br>

_US 05.02.01
As a participant, I want to grant another participant permission to follow my most recent mood event._<br>

_US 05.03.01
As a participant, I want to view as a list the most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first)._<br>

### 12. Add mood events with location. One of confused, disgust, and anger. (all with locations). Navigate to history tab and attempt to view map. Set (latitude,longitude) to be the same as the GPS in the emulator to be able to view as needed. Touch to view details. Add filters into the list, to get a "filtered" mood list before viewing the map as well.
_**Result**:
<br>
Mood events are shown on map, on click of a mood event will show details. Other following mood events are displayed if near._ <br>
_**Satisfy**:_
<br>
_US 06.02.01 As a participant, I want to see a map of the mood events (showing their emotional states) from my filtered mood history list (that have locations)._ <br>

### 13. Navigate to nearby map for mood events to display all mood events around you (follower or not).
_**Result**:_ <br>
_Displays "alex", "someone", "random" mood events are shown so long those mood events have a location._<br>
_**Satisfy**:_ <br>
_US 06.04.01
As a participant, I want to see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location._<br>

### 14. Navigate to "My Feed" to view the mood events of most recent. Being able to filter mood events here. Navigate to following map to display mood events of the filtered following list
_**Result**:_ <br>
_On "alex" account, displays "someones" mood events that have a location_<br>
_**Satisfy**:_ <br>
_US 06.03.01
As a participant, I want to see a map of the mood events (showing their emotional states and the username) from my filtered mood following list (that have locations)._<br>

_US 05.04.01 As a participant, I want to filter my mood following list to show only mood events that occurred in the most recent week._<br>

_US 05.05.01 As a participant, I want to filter my mood following list to show only mood events with a particular emotional state._<br>

_US 05.06.01 As a participant, I want to filter my mood following list to show only mood events whose reason why text contains a given word._<br>



