# Moods
**US 01.01.01: As a participant I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation.** <br>
**US 01.02.01: As a participant I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame and surprise.** <br>
**US 01.03.01: As a participant I want consistent emoticons and colors to depict and distinguish the emotional states in any view.** <br>
**US 06.01.01: As a participant, I want to optionally attach my current location to a mood event.** <br>


**Use Case 1: Add Mood Event**

|Category| Description |
| :------------- |:-------------|
| Name      | Add Mood Event
| Participating Actors| Participant
| Goals | Add a mood event to the participant's mood list
| Triggers | Participant has a mood they would like to add
| Pre-Condition | Participant knows their emotional state
| Post-Condition | Mood event is added to mood history with current date and time, required emotional state, optional trigger (photo or text), optional location and optional social situation. Consistent emoticons and colors depicts and distinguishes the emotional state.
| Basic Flow | 1. Participant indicates they would like to add a mood event <br> 2. System prompts participant to select an emotional state, trigger and social situation <br> 3. Participant enters emotional state <br> 4. System saves mood event to participants mood list and server with corresponding emoticon and color depicting and distinguishing the emotional state <br> 5. System directs participant back to "My Profile", showing their new mood event was their corresponding emoticon and color background.
| Alternate Flow | 3.0 Participant enters emotional state and any combination of optional fields (location/picture etc.) <br> 3.1 System saves mood event to mood history with corresponding emoticon and color depicting and distinguishing the emotional state as well as optional details <br><br> 4.0 System is unable to store the changes due to server error <br> 4.1 Changes are stored locally until connection is made so long the app is still running <br> 4.2 Upon connection, synchronize changes
| Exceptions | 3.00 Participant does not enter an emotional state <br> 3.01 System prompts participant to enter emotional state <br> 3.02 Participant enters emotional state <br> 3.03 System saves mood event <br><br> 3.10 Participant submits a picture that is too large <br> 3.11 System notifies participant that picture size is too large <br> 3.12 System saves the mood event without a picture <br><br> 4.0 System will not save mood event <br> 4.1 System throws error to participant
| Qualities | 1. You are able to add a mood event without an internet connection.
| Includes |
| Extends | Offline Sync Event
| Related Artifacts |
<br>

**US 01.04.01: As a participant I want to view a given mood event and all its available details.** <br>

**Use Case 2: View Mood Event**

|Category| Description |
| :------------- |:-------------|
| Name      | View Mood Event
| Participating Actors| Participant
| Goals | View a mood event and its details
| Triggers | Participant has a mood event they would like to view
| Pre-Condition | 1. Participant knows which mood event they would like to view <br> 2. Participant is currently on a page that has a selection of mood events to view
| Post-Condition | The corresponding mood event details is displayed to the participant.
| Basic Flow | 1. Participant clicks which mood event they would like to view <br> 2. System displays the corresponding mood event with its details to the participant <br> 
| Alternate Flow | 
| Exceptions | 
| Qualities |
| Includes | View Mood History <br> View Mood Following List
| Extends | Offline Sync Event
| Related Artifacts |
<br>

**US 01.05.01: As a participant I want to edit the details of a given mood event of mine.** <br>

**Use Case 3: Edit Mood Event**

|Category| Description |
| :------------- |:-------------|
| Name      | Edit Mood Event
| Participating Actors| Participant
| Goals | Edit a mood event of the participant
| Triggers | Participant indicates they would like to edit a mood event.
| Pre-Condition | Participant intends on editing a mood event in their mood history list
| Post-Condition | The corresponding mood event has been edited to the participant's specification.
| Basic Flow | 1. Participant long clicks which mood event they would like to edit and press to edit <br> 2. Participant edits the details of the mood event to their specification <br> 3. System saves the mood event with the edits the participant has made along with the current date.
| Alternate Flow | 2. Participant edits the details of the mood event to their specification <br> 2.1 Participant indicates that they would like to cancel their changes. <br> 2.2 System does not alter the mood event <br><br> 3.0 System is unable to store the changes due to server error <br> 3.1 Changes are stored locally until connection is made so long the app is still running <br> 3.2 Upon connection, synchronize changes
| Exceptions | 2.0 Upon detail entry with a picture that is too big <br> 2.1 System allows edit but with no picture set in place 
| Qualities | 1. If the participant does not enter a change for the emotional state, the emotional state will remain unedited instead of being saved as a null emotional state <br> 2. System will not allow an option for the participant to edit a mood event that is not on their profile <br> 3. Able to configure your mood event without the need of an online connection
| Includes | View Mood History
| Extends |
| Related Artifacts |


**US 01.06.01: As a participant I want to delete a given mood event of mine.** <br>

**Use Case 4: Delete Mood Event**

|Category| Description |
| :------------- |:-------------|
| Name      | Delete Mood Event
| Participating Actors| Participant
| Goals | Delete a mood event of the participant
| Triggers | Participant indicates they would like to delete a mood event.
| Pre-Condition | Participant is currently on their mood history
| Post-Condition | 1. The corresponding mood event is deleted
| Basic Flow | 1. Participant long clicks which mood event they would like to delete <br> 2. Participant clicks on delete amongst their options <br> 3. System deletes the corresponding mood event and updates list
| Alternate Flow |
| Exceptions |
| Qualities | 1. System will not allow an option for the participant to delete a mood event that is not on their profile <br> 2. Able to delete mood event without the need of an internet connection
| Includes | View Mood History
| Extends | Offline Sync Event
| Related Artifacts |

# Other Details
**US 02.01.01: As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words).** <br>

**Use Case 5: Reason by Text** <br>

|Category| Description |
| :------------- |:-------------|
| Name      | Reason by Text
| Participating Actors| Participant
| Goals | To describe mood event using a brief textual explanation
| Triggers | Navigating to textbox when adding or editing mood event
| Pre-Condition | Have navigated to a page where you are customizing and creating your mood. Description must not be more than 20 characters or 3 words
| Post-Condition | Description of mood event is within constraints when mood event is created
| Basic Flow | 1. Participant navigates to text box when adding or editing a mood event <br> 2. System prompts participant to enter no more than 3 words or 20 characters for mood event reason <br> 3. Participant enters reason for mood event under the constraints <br> 4. System validates text request
| Alternate Flow |
| Exceptions | 3.0 Participant enters more than 3 words and/or more than 20 characters <br> 3.1 Participant attempts to confirm text entry for mood event <br> 3.2 System rejects text request <br> 3.3 System returns to step 2
| Qualities | 1. Text box is already restricted to 20 characters
| Includes | Add Mood Event <br> Edit Mood Event
| Extends |
| Related Artifacts |

**US 02.02.01: As a participant, I want to express the reason why for a mood event using a photograph.** <br>


**Use Case 6: Reason by Picture** <br>

|Category| Description |
| :------------- |:-------------|
| Name      | Reason by Picture
| Participating Actors| Participant
| Goals | To describe mood event using a picture
| Triggers | Navigating to 'Browse' and selecting a picture
| Pre-Condition | Have navigated to a page when editing or adding your mood event. Must have a photograph saved on phone. Photograph must not be larger than 65536 bytes
| Post-Condition | Picture is valid and ready to be set as a reason for mood event
| Basic Flow | 1. Participant navigates to 'browse' <br> 2. Participant selects picture from file explorer <br> 3. System sets imageview as the picture <br> 4. Participant creates mood event <br> 5. System directs participant to "My Profile" and shows the mood event
| Alternate Flow | 2.0 Participant decides to go back <br> 2.1 System returns to add/edit mood event with no picture selected <br> 4.1 Participant would intends to cancel photo request <br> 4.2 Participant cancels creation of mood event
| Exceptions | 4.0 System detects picture size is greater than 65536 bytes on creation of mood event<br> 4.1 Participant is returned to "My Profile" page with a mood event with no picture (defaulted)
| Qualities | 1. Pictures can be used that were stored previously, as well as at that time with a camera <br> 2. If no picture is selected, we add a default mood picture corresponding to the mood that the mood event is.
| Includes | Add Mood Event <br> Edit Mood Event
| Extends |
| Related Artifacts |


**US 02.03.01: As a system administrator, I want the storage for each photographic image to be under 65536 bytes.** <br>


**Use Case 7: Set Photograph Storage Limit** <br>

|Category| Description |
| :------------- |:-------------|
| Name      | Set Photograph Storage Limit
| Participating Actors| Administrator
| Goals | To stop images from being uploaded that are larger than 65536 bytes
| Triggers | Administrator intends on setting limit on photograph size to 65536 bytes
| Pre-Condition | Administrator is on a hidden settings page
| Post-Condition | Photograph size limit is set
| Basic Flow | 1. Administrator intends on setting storage limit for photographs <br> 2. System prompts administrator to allow set limit of 65536 bytes <br> 3. Administrator allows limit to be set
| Alternate Flow | 3. Administrator does not allow limit to be set
| Exceptions |
| Qualities | 1. Limit is automatically set unless intended to manually be turned off.
| Includes |
| Extends | Reason by Picture
| Related Artifacts |
<br>

**US 02.04.01: As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd.** <br>


**Use Case 8: Social Event** <br>

|Category| Description |
| :------------- |:-------------|
| Name      | Social Event
| Participating Actors| Participant
| Goals | To specify social situation as one of the following: alone, with one other person, with two to several people, with a crowd, or none
| Triggers | Navigate to social setting selector
| Pre-Condition | Have navigated to a page where you are editing and adding a mood event
| Post-Condition | Social setting is set to one of the provided options
| Basic Flow | 1. Participant navigates to social setting selector <br> 2. System prompts participant to select setting <br> 3. Participant selects social setting <br> 4. System sets social setting
| Alternate Flow |
| Exceptions |
| Qualities |
| Includes | Add Mood Event <br> Edit Mood Event
| Extends |
| Related Artifacts |

# Profile
**US 03.01.01: As a user, I want a profile with a unique username.** <br>

**Use Case 9: Check Unique Name**

|Category| Description |
| :------------- |:-------------|
| Name| Check Unique Name
| Participating Actors| Participant
| Goals | Check for duplicate names in the system.
| Triggers | Participant attempts to register a username already in the system.
| Pre-Condition | Some username is already in the system
| Post-Condition | Username registration is rejected and is not entered into the system
| Basic Flow | 1. Participant enters a name already taken <br> 2. Participant clicks on 'signup' <br> 3. System checks if username taken <br> 4. System prompts the participant that the name has been taken
| Alternate Flow | 4. Username is not taken <br> 4.1 System creates a new participant <br> 4.2 System sends the new participant to their "My Feed" page
| Exceptions | 3. Empty username field <br> 3.1 System prompts invalid input to participant
| Qualities | 
| Includes |
| Extends |
| Related Artifacts |
<br>

# Mood History
**US 04.01.01: As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first).**<br>
**Use Case 10: View Mood History**

|Category| Description |
| :------------- |:-------------|
| Name      | View Mood History
| Participating Actors| Participant
| Goals | To view mood history as a list, sorted by date, in reverse chronological order
| Triggers | Navigate to history tab on the participant's profile and select most recent to sort it to most recent
| Pre-Condition | Have navigated to a user's profile
| Post-Condition | Mood history is shown as a list, sorted by date in reverse chronological order
| Basic Flow | 1. Participant navigates to history tab <br> 2. Participant sets a requirement to sort by most recent <br> 3. Participant presses 'apply filters' <br> 4. List gets sorted to show most recent on the top of the list
| Alternate Flow | 2.0 Participant sets other filters with the most recent <br> 2.1 List gets sorted to show most recent on the top of the list with mood events satisfying the filter requirements
| Exceptions |
| Qualities | 1. System will not attempt to sort the mood history list if the length of the list is less than 1, preventing any unnecessary procedures done and errors made (sorting empty lists)
| Includes |
| Extends |
| Related Artifacts |


**US 04.02.01
As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week.<br>**
**Use Case 11: Filter Mood History**

|Category| Description |
| :------------- |:-------------|
| Name      | Filter Mood History
| Participating Actors| Participant
| Goals | To view mood history as a list, showing only mood events that occurred in the most recent week
| Triggers | Navigating to a filter option
| Pre-Condition | Have navigated to your profile and their history tab
| Post-Condition | Mood history is filtered to show only mood events that occurred in the most recent week
| Basic Flow | 1. Participant checks off filter by recent week <br> 2. Participant clicks on 'apply filters' <br> 3. Filtered mood events satisfying the requirements are displayed as a list
| Alternate Flow | 1.0 Participant checks off multiple filters <br> 1.1 Participant clicks on 'apply filters' <br> 1.2 Filtered mood events satisfying the multiple requirements are displayed as a list
| Exceptions |
| Qualities |
| Includes | View Mood History
| Extends |
| Related Artifacts |


**US 04.03.01: As a participant I want to filter my mood history list to show only mood events with a particular emotional state**

**Use Case 12: Filter by Emotional State**

|Category| Description |
| :------------- |:-------------|
| Name      | Filter by Emotional State
| Participating Actors| Participant
| Goals | Display mood history list to show only mood events with a particular emotional state
| Triggers | Participant enters an emotional state they would like to filter by
| Pre-Condition | 1. Participant knows what emotional state they want to filter by <br> 2. Participant is currently in their history tab
| Post-Condition | Mood history list is displayed filtered by the specified emotional state
| Basic Flow | 1. Participant selects an emotional state to filter by <br> 2. Participant clicks on 'apply filters' <br> 3. Displays filtered mood history list that is filtered by the specified emotional state
| Alternate Flow | 1.0 Participant selects multiple filters including emotional state <br> 1.1 Participant clicks on 'apply filters' <br> 1.3 Displays filtered mood list with mood events satisfying the multiple requirements
| Exceptions |
| Qualities | 
| Includes | View Mood History
| Extends |
| Related Artifacts |
<br>

**US 04.04.01: As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word.**

**Use Case 13: Filter by Reason**

|Category| Description |
| :------------- |:-------------|
| Name      | Filter by Reason
| Participating Actors| Participant
| Goals | Display mood history list to show only mood events whose reason why text contains a given word.
| Triggers | Participant enters an emotional state they would like to filter by.
| Pre-Condition | 1. Participant knows what word in the reason why text they want to filter by <br> 2. Participant is currently in a view that has a mood history list
| Post-Condition | Mood history list is displayed filtered by the word in the reason why text
| Basic Flow | 1. Participant enters a word in the reason why text they would like to filter by <br> 2. Participant clicks on 'apply filters' <br> 3. The system displays a mood history list that is filtered by the word in the reason why text
| Alternate Flow | 1.0 Participant selects multiple filters including a reason <br> 1.1 Participant clicks on 'apply filters' <br> 1.3 Displays filtered mood list with mood events satisfying the multiple requirements
| Exceptions | 
| Qualities | 
| Includes | View Mood History
| Extends |
| Related Artifacts |
<br>

# Mood Following and Sharing
**US 05.01.01: As a participant, I want to ask another participant to follow their most recent mood event.**<br>

**Use Case 14: Follow Participant**

|Category| Description |
| :------------- |:-------------|
| Name      | Follow Participant
| Participating Actors| Participant, Participant to follow
| Goals | Request to follow another participant's mood events
| Triggers | Participant searches another participant
| Pre-Condition | 1. Participant knows who they are following <br> 2. Target profile must be valid <br> 3. The 'Follow' button must be available and not 'Cancel' for some mood event
| Post-Condition | Participant successfully requested to follow the target participant's mood events
| Basic Flow | 1. Participant navigates to the 'Following' part of their account <br> 2. Participant clicks on 'search' <br> 3. Participant enters an EXACT name (lower case) <br> 4. Participant clicks on 'search' <br> 5. System displays the name in a list <br> 6. Participant clicks on name on the list to follow <br> 7. System sends the other participant a request to follow
| Alternate Flow |
| Exceptions | 4.0 Participant's search returns no matching profiles <br> 4.1 Nothing is displayed on the list
| Qualities | 
| Includes | 
| Extends |
| Related Artifacts |


**US 05.02.01: As a participant, I want to grant another participant permission to follow my most recent mood event.**<br>
**Use Case 15: Handle Request**

|Category| Description |
| :------------- |:-------------|
| Name      | Handle Request
| Participating Actors| Participant
| Goals | Accept or deny requests sent by other participants
| Triggers | Participant views follow requests
| Pre-Condition | Requests must be visible under the "Follower Requests" tab
| Post-Condition | 1. Profile request removed from "Follower Requests" tab <br> 2. Both participants have themselves in following/follower
| Basic Flow | 1. Participant checks on "Follower Requests" <br> 2. Participant accepts some participant's request <br> 3. System saves follower and following relation between the two participants
| Alternate Flow | 1. Participant denies request for a follow <br> 2. System does not save the follower's profile to the mood event
| Exceptions | 
| Qualities | 1. Displays the following participant's most recent mood event after the relationship has been made
| Includes | Follow Participant
| Extends |
| Related Artifacts |

**US 05.03.01: As a participant, I want to view as a list the most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first).**<br>
**Use Case 16: View Mood Following List**

|Category| Description |
| :------------- |:-------------|
| Name      | View Mood Following List
| Participating Actors| Participant, Following Participants
| Goals | View in reverse chronological order the list of mood events of your following participants
| Triggers | Participant wants to view the list of mood events of profiles the participant is following
| Pre-Condition | Only participants who accepted the follow request will have their recent mood events listed.
| Post-Condition | Participant is able to view the list in reverse chronological order
| Basic Flow | 1. Participant navigates to "My Feed" <br> 2. System displays the list in reverse chronological order sorted by date and time of your recent mood events that your following participants have
| Alternate Flow | 1.0 Participant sets filters on the following list <br> 1.1 Displays the filtered mood following list
| Exceptions | 1. Participant has no accepted requests <br> 1.1 Nothing is shown
| Qualities | 1. View the mood events of your following participants with applied filters if desired
| Includes | Follow Participant
| Extends | Handle Filter Event
| Related Artifacts |
<br>


**US 05.04.01: As a participant, I want to filter my mood following list to show only mood events that occurred in the most recent week.**

**US 05.05.01: As a participant, I want to filter my mood following list to show only mood events with a particular emotional state.**

**US 05.06.01: As a participant, I want to filter my mood following list to show only mood events whose reason why text contains a given word.**

**Use Case 17: Handle Filter Event**

|Category| Description |
| :------------- |:-------------|
| Name      | Handle Filter Event
| Participating Actors| Participant
| Goals | Filter the mood following list
| Triggers | Participant selects the filter option
| Pre-Condition | Participant knows what they want to filter
| Post-Condition | Participant is able to view the new "Following" mood list under the filters applied
| Basic Flow | 1. Participant indicates they would like to select any filter to their mood following list <br> 2. Participant clicks on apply filters <br> 3. System applies filter and displays the filtered list accordingly
| Alternate Flow | 1.0 Participant indicates that they would like to apply combinations of filters to their mood following list <br> 1.1 Participant clicks on 'apply filters' <br> 1.2 System applies the filters and displays the resulting list
| Exceptions | 
| Qualities | 
| Includes | View Following List
| Extends |
| Related Artifacts |

# Geolocation and Maps
**US 06.01.01: As a participant, I want to optionally attach my current location to a mood event.** <br>


**Use Case 18: Add Location**

|Category| Description |
| :------------- |:-------------|
| Name| Add Location
| Participating Actors| Participant
| Goals | Include the participant's location during a new mood event
| Triggers | Participant would like to add their location during a new mood event
| Pre-Condition | Participant is currently adding/editing a mood event
| Post-Condition | Participant's current or pre-set location is included to the mood event that is added
| Basic Flow | 1. Participant indicates that they would like to add a mood event <br> 2. System prompts participant to enter emotional state, optional trigger, optional social situation, and check mark box to optionally add their current location <br> 3. Participant enters details and indicates that their current location should be added <br> 4. System will save mood event details including location to their mood history and database
| Alternate Flow | 3.0 Participant enters details and indicates that they want to set a location manually with a latitude and longitude <br> 3.1 System saves the mood event with the location
| Exceptions |
| Qualities | 1. Able to save locations without any data connection 2. Able to save locations through manual input of latitude and longitude
| Includes | Add Mood Event <br> Edit Mood Event
| Extends |
| Related Artifacts |


**US 06.02.01: As a participant, I want to see a map of the mood events (showing their emotional states) from my filtered mood history list (that have locations).** <br>


**Use Case 19: Mood History Map**

|Category| Description |
| :------------- |:-------------|
| Name| Mood History Map
| Participating Actors| Participant
| Goals | Display map of mood events (emotional states) with locations from filtered mood history list
| Triggers | Participant would like to view the map of their mood history list
| Pre-Condition | Mood history list contains mood events with locations
| Post-Condition | Map of mood events with locations are displayed
| Basic Flow | 1. Participant indicates that they would like to check the map of their filtered mood history list <br> 2. System displays map of mood events following the what is left after the filter 
| Alternate Flow | 2.0 System displays an empty map due to no mood events containing a location
| Exceptions |
| Qualities | 1. Initial loadout of map is required. Future usage will not require the initial loadout of the map.
| Includes | View Mood History
| Extends | Filter By Reason <br> Filter By Emotional State
| Related Artifacts |


**US 06.03.01: As a participant, I want to see a map of the mood events (showing their emotional states and the username) from my filtered mood following list (that have locations).** <br>


**Use Case 20: Mood Following Map**

|Category| Description |
| :------------- |:-------------|
| Name| Mood Following Map
| Participating Actors| Participant, Following Participants
| Goals | Display map of mood events (emotional states and username) from the participants filtered mood following list that has a location
| Triggers | Participant would like to view the map of their mood following list
| Pre-Condition | Mood following list contains mood events with locations
| Post-Condition | Map of mood event details displayed to participant in according to the filtered list
| Basic Flow | 1. Participant indicates that they would like to view the map of their filtered following list <br> 2. System will display a map that shows the mood event details in accordance to the filtered following list.
| Alternate Flow | 2.0 System displays empty due to no followers or followers with no location set at most recent mood event
| Exceptions |
| Qualities |
| Includes | Handle Filter Event <br> View Mood Following List
| Extends |
| Related Artifacts |


**US 06.04.01: As a participant, I want to see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location.** <br>


**Use Case 21: Recent Nearby Map**

|Category| Description |
| :------------- |:-------------|
| Name| Recent Nearby Map
| Participating Actors| Participant
| Goals | Display a map with recent mood events of every participant within 5km that has a location attached.
| Triggers | Participant would like to view nearby mood events
| Pre-Condition | There are mood events with a location within 5km of the participant
| Post-Condition | Map is shown that displays all recent mood events with a location within 5km of the participant's current location
| Basic Flow | 1. Participant indicates that they would like to view nearby mood events <br> 2. System displays the most recent mood events from other participants nearby the user within 5km
| Alternate Flow |
| Exceptions |
| Qualities |
| Includes |
| Extends | Handle Filter Event
| Related Artifacts |


# "Wow" Factor

**US 02.04.01: As a participant, I want to be able to see a statistical information about a user's mood over time as a feature of a user's profile.**

**Use Case 22: Statistical Event** <br>

|Category| Description |
| :------------- |:-------------|
| Name      | Statistical Event
| Participating Actors| Participant
| Goals | To be able to see statistical information as a graph about a participant's mood history between a time range
| Triggers | Navigate to the summary tab on a user's profile
| Pre-Condition | Have navigated to a user's summary tab
| Post-Condition | Statistical information about profile is provided on a graph
| Basic Flow | 1. Participant navigates to summary tab <br> 2. Participant is able to see statistical information about your history<br>
| Alternate Flow | 2.0 Participant sets different settings that they desire <br> 2.1 System sets graph under the conditions
| Exceptions |
| Qualities | 1. Zoom in on specific areas such as the days shown <br> 2. Clickable scrolling throughout the days
| Includes |
| Extends | View Mood History
| Related Artifacts |

<br>

# Offline Behavior

**US 07.01.01: As a participant, I want to add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity.**

**Use Case 23: Offline Sync Event**

|Category| Description |
| :------------- |:-------------|
| Name      | Offline Sync Event
| Participating Actors| Participant
| Goals | Sync offline changes to online
| Triggers | Participant has made changes in offline mode
| Pre-Condition | Participant must be offline mode (no data connection)
| Post-Condition | Changes are synchronized when the device regains data connectivity
| Basic Flow | 1. Participant adds/deletes/edits their mood event while in offline mode <br> 2. Device regains connectivity <br> 3. Changes made are synchronized
| Alternate Flow |
| Exceptions | 3.0 Changes are not synchronized due to server error
| Qualities | 1. Able to add location coordinates without connection, and syncs as connection is found
| Includes | 
| Extends | Add Mood Event, Delete Mood Event, Edit Mood Event.
| Related Artifacts |









