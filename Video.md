Here is the procedure that was followed in the video to demonstrate all the functionalities that were required <br>

A clean elastic server is assumed and lower case spelling is required. Upon successful execution of manipulation of the mood event or participant (following/follower), display in RESTclient the results.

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

### (Transitional) 3. Signup as "someone", go back to activity and login as "someone" and direct to "My Profile" -> "+" to create a mood event. <br>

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
### 7. Go back and press "Edit", then change mood to "Happy", setting to "One Other", include location (check box), and browse for a picture to include and finalize edit.
_**Result**:
<br>
Mood event is edited to new properties._ <br>
<br>
_**Satisfy**:
<br>
US 01.05.01 As a participant, I want to edit the details of a given mood event of mine._ <br>

_US 02.02.01 As a participant, I want to express the reason why for a mood event using a photograph._ <br>

_US 06.01.01 As a participant, I want to optionally attach my current location to a mood event._ <br>

### (Transitional) 8. Add 2 mood events with "Happy" and trigger as "lonely" (one with location) and 2 mood events with "Anger" (one with location) and trigger as "301". Add one random mood event of any kind.

### 9. Delete using the button in "My Profile" page to get rid of the random mood event created.
_**Result**:
<br>
Deletes the mood event._ <br>
_**Satisfy**:
<br>
US 01.06.01 As a participant, I want to delete a given mood event of mine._ <br>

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
