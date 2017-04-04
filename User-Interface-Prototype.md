### Login

![login](http://i.imgur.com/ItB7krO.png)

This is the login screen when the user launches the application.  To authenticate the user, the system matches the users login name and their device information.  Alternatively, the user can enter a user name and choose the sign up option.  The system will automatically create an account for the user and log the user in.  An error appears if the username is already taken.

![loginError](http://i.imgur.com/UPAFxhT.png)

### Users Feed
#### Users Feed Chart View 

![UsersFeedChartView](http://i.imgur.com/tgTZUNC.png)

User is presented with this view when they log in.  This view represents the activity of the people the user is following.  The chart and list icons on the top left are for displaying moods in chart view and [list view](#users-feed-list-view), respectively.  Anywhere in the application, the user can return to the feed from the drop down menu in the top left.  The person icon with a plus brings the user to the [search](#search) menu, where they can search for people to follow.  If the user clicks on any of the moods, a [dialog box](#dialog-box) with the moods information appears.  There is a link inside the dialog box, where the user can access the [mood view](#mood-view) belonging to the person that created the mood.  Clicking on the map icon brings the user to the [map view](#users-feed-map-view).  The search bar allows the user to  filter by:

* the mood (i.e. by typing ?happy or using the advanced search menu (not shown in prototype))
* the trigger (i.e. #exam or using the advanced search menu (not shown in prototype))
* the social environment (i.e. >alone or using the advanced search menu (not shown in prototype)))
* the location (i.e. @edmonton or using the advanced search menu (not shown in prototype)))
* the location range (there will be advanced search menu for this)
* the time range (there will be advanced search menu for this) 
* forward or reverse chronological order (there will be advanced search menu for this)
* by default moods are shown in reverse chronological order and all moods are displayed 

#### Users Feed List View

![FeedListView](http://i.imgur.com/aKj0e0r.png)

#### Users Feed Map View

![FeedMapView](http://i.imgur.com/oUYYmQn.png)

There are two icons inside the map view in the bottom right corner.  Toggling the left icon on lets the user view the moods of everyone (including the people the user isn't following) within a 5km radius of the user. Toggling the right icon on brings up dialog boxes that includes information about the mood.  If the dialog box is hidden/overload by another dialog box, the user can tap on the box or the mood icon to bring it to the front.  

![FeedMapViewIcons](http://i.imgur.com/TDgtnYP.png)

#### Dialog box

![DialogBox](http://i.imgur.com/fzrBZoU.png)

The dialog box containing the mood info appears whenever a user taps on a mood in the chart or list views of the news feed or profile page.  

### Followings Profile

#### Recent tab

![FollowingsProfile](http://i.imgur.com/4C2KHxA.png)

This is a profile of one of the people the user is following.  The Recent tab displays the most recently posted mood. The [History tab](#history-tab) displays the persons mood history and includes a search feature.  The [Summary tab](#summary-tab) contain summary statistics about the users mood.  

#### History tab

![FollowingGridView](http://i.imgur.com/ekN7Dpz.png)
![FollowingListView](http://i.imgur.com/ioPLyGj.png)
![FollowingMapView](http://i.imgur.com/XQzdZe8.png)

The History tab displays a record of all of the users moods.  The records can be viewed in grid or list view by pressing on the icons in the top left.  Additionally, displayed moods can be filtered using the search function.  The map icon allows the user to view moods that have geolocation information.  Likewise, the user can use the search feature to filter moods.  Toggling the dialog icon on at the bottom right will display info about moods on the map. 

#### Summary tab

![SummaryCalendarView](http://i.imgur.com/cu5oKL5.png)
![SummaryLineGraphView](http://i.imgur.com/F2l6J5I.png)

The Summary tab displays statistical information about the users mood over a specified time range.  

### Mood View

#### Current viewed Mood

![CurrentViewedMood](http://i.imgur.com/Eu8UQeV.png)

The mood view contains information about a single mood.  Each mood has a distinct color theme and emoticon associated with it.  This view includes information about:
* the username of the creator of the mood,
* the date the mood was created,
* the social setting surrounding the mood (represented by an icon),
* the trigger for the mood (a 20 character or 3 word line), 
* an image associated with the mood, and
* the location where the mood was perceived.

Swiping left changes the view to a [previous mood](#previous-mood), belonging to the same person, and swiping right changes the view to the [next mood](#next-mood), that is more recent.  If the user is accessing the mood from the news feed, swiping down switches to previous moods in the feed, and swiping up switches to next moods in the feed.  Tapping on the username changes the view to the [followings profile](#followings-profile).  Tapping on the back icon at the bottom right returns the user to where the mood was initiated.  If the user swiped to another mood (current mood), the user is returned to the same initiator activity but the focus is on the current mood.  

#### Previous Mood

![PreviousMood](http://i.imgur.com/FwZvZ00.png)
#### Next Mood

![NextMood](http://i.imgur.com/1C5a0to.png)

### Users Profile

#### Recent tab

![UsersProfile](http://i.imgur.com/hUnGA2u.png)

In the users profile, the user can create a mood using the 'plus' icon or [edit moods](#edit-mood) and [delete moods](#delete-mood). 

#### History tab

![UsersProfileGridView](http://i.imgur.com/2zhShjp.png)
![UsersProfileGridViewDelete](http://i.imgur.com/I9JT45n.png)
![UsersProfileListView](http://i.imgur.com/BNNlEGo.png)

The History tab displays information about all of the user's moods and the user can filter which moods to display using the search function.  Additionally, from the graph and list tabs, the users can select moods to edit and delete.  In the graph view, this is achieved by performing a long press on the desired mood, after which icons for edit and delete will appear.  Tapping the edit icon will open the [Edit Mood](#edit-mood) view and tapping the delete icon will trigger a dialog that confirms if the user is certain about deleting the mood.  If the mood is deleted, the mood is removed from the list of moods and the view is refreshed.  Tapping anywhere else hides the edit and delete icons again.  In the list views, there are edit and delete icons beside each mood item.      

### Create Mood

![CreateMood](http://i.imgur.com/U2wxHdn.png)

The Create Mood view allows the user to create new moods.  The new mood will be added to the user's list of moods and will show up in the [recent tab](#users-profile) of the users profile.  Exiting the Create Mood View brings the user back to the [recent tab](#users-profile). 

### Edit Mood

![EditMood](http://i.imgur.com/0AW93OY.png)

The Edit Mood view allows users to edit moods.  Tapping the cancel button undoes any changes and tapping the save button saves the changes.  In either case, the user is returned to the view where they initiated the edit.  If the mood is edited, then changes are reflected in the users profile.  

### Search

![Search](http://i.imgur.com/CQEDNTG.png)

The Search view allows the user to search for other users to follow.  It is accessed from the person with a plus icon in the [User's feed](#users-feed).  The follow button on the right of each user can be in 1 of three states: 

* Follow represents that the user is not currently following the person 
* Cancel request means that the user has requested to follow the person, however the person has not yet approved the request, and the user can cancel the request if they wish.  
* A grayed out follow means that the user is already following the person.

By requesting to follow the person, the user reveals their profile details to the person unless they cancel the request.

### Manage Followers

#### Following

![Following](http://i.imgur.com/7vEL08e.png)

#### Followers

![Followers](http://i.imgur.com/WimRIMB.png)

#### Follow Requests

![FollowRequests](http://i.imgur.com/rSm5iPP.png)

The Manage Followers view allows the user to keep track of the people they are following and their followers.  The delete icon on the right hand side of each person allows the user to remove the person from their following or follower list.  A dialog box will appear when it is tapped to confirm the users action.  In the Follow Request tab, the user can see a list of people who wish to follow them.  In each tab, the user can tap on the person in the list to see the persons profile.

### Follow Notification

![FollowNotification](http://i.imgur.com/uXZ8KMx.png)

There will be a toast on the screen if someone requests to follow the user.  Tapping the approve link approves the person as a follower.

Notes:
* emoticons will eventually have different faces

Citation:
* Images taken from: http://imgur.com/gallery/LdQtb

