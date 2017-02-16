###Login

![login](http://i.imgur.com/uf8taBj.png)

This is the login screen when the user launches the application.

###Users Feed
####Users Feed Chart View 

![UsersFeedChartView](http://i.imgur.com/FXHlD6o.png)

User is presented with this view when they log in.  This view represents the activity of the people the user is following.  The chart and list icons on the top left are for displaying moods in chart view and [list view](#users-feed-list-view), respectively.  Anywhere in the application, the user can return to the feed from the drop down menu in the top left.  The person icon with a plus brings the user to the [search](#search) menu, where they can search for people to follow.  If the user clicks on any of the moods, the user is brought to the [mood view](#mood-view) belonging to the person that created the mood.  Clicking on the map icon brings the user to the [map view](#users-feed-map-view). 

####Users Feed List View

![FeedListView](http://i.imgur.com/SysMiYj.png)

####Users Feed Map View

![FeedMapView](http://i.imgur.com/gEl991c.png)

###Followings Profile

####Recent tab

![FollowingsProfile](http://i.imgur.com/HRyHOzx.png)

This is a profile of one of the people the user is following.  The Recent tab displays the most recently posted mood. Other tabs are the [History tab](#history-tab) and the [Summary tab](#summary-tab).   

####History tab

![FollowingGridView](http://i.imgur.com/8avclkc.png)
![FollowingListView](http://i.imgur.com/dhVDxiR.png)
![FollowingMapView](http://i.imgur.com/H43oyTt.png)

The History tab displays a record of all of the users moods.  The records can be viewed in grid or list view by pressing on the icons in the top left.  Additionally, displayed moods can be filtered using the search function.  There will be advanced search options (or keywords prefixed by symbols representing the type of search) where the user can filter by:
* the mood 
* the trigger
* the social environment
* the location
* the location range 
* the time range
* forward or reverse chronological order
* by default moods are shown in reverse chronological order and all moods are displayed 

The map icon allows the user to view moods that have geolocation information.  Likewise, the user can use the search feature to filter moods.  Tapping on a mood in the grid or list views will open up the [Mood View](#mood-view) for that mood.

####Summary tab

![SummaryCalendarView](http://i.imgur.com/8QRxt3s.png)
![SummaryLineGraphView](http://i.imgur.com/96gIaA9.png)

The Summary tab displays statistical information about the users mood over a specified time range.  

###Mood View

####Current viewed Mood

![CurrentViewedMood](http://i.imgur.com/GtTFYHi.png)

The mood view contains information about a single mood.  Each mood has a distinct color theme and emoticon associated with it.  This view includes information about:
* the username of the creator of the mood,
* the date the mood was created,
* the social setting surrounding the mood (represented by an icon),
* the trigger for the mood (a 20 character or 3 word line), 
* an image associated with the mood, and
* the location where the mood was perceived.

Swiping left changes the view to a [previous mood](#previous-mood), belonging to the same person, and swiping right changes the view to the [next mood](#next-mood), that is more recent.  Tapping on the username changes the view to the [followings profile](#followings-profile).

####Previous Mood

![PreviousMood](http://i.imgur.com/OOee8dd.png)

####Next Mood

![NextMood](http://i.imgur.com/S20hFfJ.png)

###Users Profile

####Recent tab

![UsersProfile](http://i.imgur.com/NCsPSkS.png)

In the users profile, the user can create a mood using the 'plus' icon or [edit moods](#edit-mood) and [delete moods](#delete-mood).  The recent tab displays the user's most recent mood.  

####History tab

![UsersProfileGridView](http://i.imgur.com/7ZFgdxi.png)
![UsersProfileGridViewDelete](http://i.imgur.com/GaYcQMK.png)
![UsersProfileListView](http://i.imgur.com/C7Tjshz.png)
![UsersProfileMapView](http://i.imgur.com/WyQisKQ.png)

The History tab displays information about all of the user's moods and the user can filter which moods to display using the search function.  Additionally, from the graph and list tabs, the users can select moods to edit and delete.  In the graph view, this is achieved by performing a long press on the desired mood, after which icons for edit and delete will appear.  Tapping the edit icon will open the [Edit Mood](#edit-mood) view and tapping the delete icon will trigger a dialog that confirms if the user is certain about deleting the mood.  If the mood is deleted, the mood is removed from the list of moods and the view is refreshed.  Tapping anywhere else hides the edit and delete icons again.  In the list views, there are edit and delete icons beside each mood item.     

####Summary tab

![UsersProfileSummaryLineGraph](http://i.imgur.com/SSznoa7.png)
![UsersProfileSummaryCalendar](http://i.imgur.com/bNxuXbu.png)

The Summary tab contains statistical information about the user's moods over a specified time range.  The information is generated from the user's posts and updated automatically each time the page is visited.  

###Create Mood

![CreateMood](http://i.imgur.com/wL5HHPa.png)

The Create Mood view allows the user to create new moods.  The new mood will be added to the user's list of moods and will show up in the [recent tab](#users-profile) of the users profile.  Exiting the Create Mood View brings the user back to the [recent tab](#users-profile). 

###Edit Mood

![EditMood](http://i.imgur.com/mQ7wBT1.png)

The Edit Mood view allows users to edit moods.  Tapping the cancel button undoes any changes and tapping the save button saves the changes.  In either case, the user is returned to the view where they initiated the edit.  If the mood is edited, then changes are reflected in the users profile.  

###Search

![Search](http://i.imgur.com/beYZTJP.png)

The Search view allows the user to search for other users to follow.  It is accessed from the person with a plus icon in the [User's feed](#users-feed).  The follow button on the right of each user can be in 1 of three states: 

* Follow represents that the user is not currently following the person 
* Cancel request means that the user has requested to follow the person, however the person has not yet approved the request, and the user can cancel the request if they wish.  
* A grayed out follow means that the user is already following the person.

By requesting to follow the person, the user reveals their profile details to the person unless they cancel the request.

###Manage Followers

####Following

![Following](http://i.imgur.com/UN6R6pu.png)

####Followers

![Followers](http://i.imgur.com/qwgKXgD.png)

####Follow Requests

![FollowRequests](http://i.imgur.com/jLtK1jH.png)

The Manage Followers view allows the user to keep track of the people they are following and their followers.  The delete icon on the right hand side of each person allows the user to remove the person from their following or follower list.  A dialog box will appear when it is tapped to confirm the users action.  In the Follow Request tab, the user can see a list of people who wish to follow them.  In each tab, the user can tap on the person in the list to see the persons profile.

Notes:
* emoticons will eventually have different faces
* could be more user friendly to have mood views as dialog boxes rather than a new activity
* or have dialog boxes with a button/link to the mood view (which is more accommodating of future changes like comments)
* swiping up and down could navigate between mood views in the news feed, whereas swiping left and right navigates between mood views belonging to the same user 
* each mood view will have a back button that brings the user back to the activity where the mood view was initiated, but focused on the current mood (the user may have swiped to another mood view).  