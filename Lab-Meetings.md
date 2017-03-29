**Feb. 14**

Progress
* held group meeting on Saturday to divide tasks
* looked over UI prototype

Discussing Requirements
* use cases document shows the required fields
* i.e. handling exceptions. for example, if photo is too big?  how do you want to handle it?  compress photo/reject it/etc.
* user stories up top and user cases will reference user stories up top
* number use cases (will be used in release planning)
* nice but not mandatory to have images on GitHub
* real app should look better than prototype (but probably wont lose  marks)
* requirements/UI can adapt/change
* google markdown cheat sheet (first link)
* networking and elastic search typically take longer
* tabs can be difficult to work with 
* marks are based on functionalities
* graph/list could be a stretch goal
* libraries for doing charts (summary is stretch goal)
* elastic search api for searching
* offline to online mode is difficult 
* 65kb is a elastic search limit (uploading something bigger will crash it) 

Attendance
* everyone

Next Steps
* start looking at project part 3
* for part 3, OO diagrams will be road map for code
* look at MVC design
* then start on the stuff for part 4 and unit testing
* post public questions on eclass first


___


**Feb. 28**

Attendance
* everyone

Discussing progress and concerns
* feedback concerning project 2 and 3
* going over UML diagrams
* activities are required, include xml widgets editText, etc.
* hard to infer relationship between AcceptRequestController and ManageFollowActivity
* participantcontroller and participant relationship is clear
* label associations or somehow make it clear (i.e. include properties in one class)
* but bad idea to make diagram a mess i.e. too many lines
* a reason not to put views on could be because we already have UI, but on flip side have to look at two documents
* partitioning MVC was a good idea
* long discussion about MVC (controller updates the model, model tells the views that its changed)
* i.e. elastic search when it comes back from server changes the model, the model will update the activities
* model is observable, views are observers
* enumerations are a good idea, and its alright to separate mood and MoodEvent
* how do photographs work? should use lossy compression method (i.e. jpeg) [professor might even consider it as extra feature] i.e. phone pictures today are all too big
* aside note: core of the course is about understanding software so should license appropriately
* each team will have their own elastic search space 
* feedback from project 2 should be fixed by next date 

Next Steps
* there needs to be some data kept locally
* have to find a way to be able to access it locally and remotely
* at the end, each person should be able to access same data from their phones
* can filter locally or with elastic search
* if you need to be able to filter offline, can't do it through elastic search
* its alright to leave some things ambiguous and clarify with the client
* reduce complexity where you can (i.e. single login) as long as you fulfill requirements

___


**Mar. 7**

Attendance
* Conner, Alex, Jordi, Pierre, Jennifer

Discussing Progress
* Temporarily using arraylist and Json to store participants
* solution - use singleton to do it instead
* singleton that has set and get participant list methods
* potentially other methods
* still need Json to sterilize data to store it on disk
* aside: primitives (i.e. string) are passed by value, objects (i.e. String) passed by reference
* look up different ways to pass things between activities
* another way is to do MVC pattern (underlying arraylist is the model)
* cite stack-overflow 
* ken's mvc slides 
* split workload between part 4 and part 5 evenly
* everything in part 4 prototype has to be working to get marks
* look at part 4 rubric
* save singleton to device disk 
* first sign up may not want to allow offline
* handle some random cases 
* should be able to filter moods offline

Next Steps
* q/a
* can ask customer for wants
* does location require a network connection?  we can save location offline 
* but mapping technology could be different (a lot are online only)
* open street maps (osm) might be easier than google maps
* but google has implemented offline maps
* in android can probably cache/download maps offline
* try creating a random activity to test these things 
* look at what native libraries are available for android
* the git files we've been having trouble with may be specific to each android studio 
* open up the files to see, ask google if i can ignore it

Individual Tasks
* Alex login
* Jennifer create and edit activity
* Jordi user profile recent tab
* Hussain user history list view (not grid) and filter
* Pierre photographs


___

**Mar. 14**

Attendance
* Everyone

Individual Tasks
* Alex elastic search, drawing icons
* Pierre geolocation
* Jordi followers and following
* Hussain unit testing and intent testing
* Jennifer summary statistics

Requirements and Concerns
* discussed individual contributions
* create references page in wiki i.e. google maps tutorial by author
* deleting moods - could do long pressing on a mood in list activity and delete/edit from there
* use singleton to transfer data between activities (the alternative is serialization - cumbersome), mvc elsewhere.  every where else always storing data back into model
* mvc observer/observable for asynchronous stuff i.e. network access 
* can do both filtering by algorithms in our code (so offline filtering of existing data) and through elastic search or if only through elastic search need to tell the user why it cant filter offline (offline)
* were using an older server version of elastic search (make sure reading appropriate documentation)
* not necessary to filter inside the map, launch the map after filtering

Demo
* could do lossy compression for images inside app (jpeg) instead of cropping
* for next weeks demo, have data in the app ahead of time (i.e. moods to show different filters)
* some bugs with filter by mood and persistency

Next Steps
* part 5
* have data prepared for next weeks demo

___

**Mar. 21**

Attendance
* Everyone

Requirements and Concerns
* discussed what we did last week
* Can talk to Ian for more in depth info on elastic search
* If using google maps, install maps only not the entire ecosystem 
* OSM is easier (https://github.com/SRomansky/osmdroidLab8)
* Emoticons need colors (user story)
* OSM droid change marker icon

Next Steps
* Alex elastic search, drawing icons
* Pierre geolocation
* Jordi followers and following
* Hussain online/offline activity (updated)
* Jennifer summary statistics/wow factor
* each person does the related unit/intent testing for their tasks
* have to present app
* changing disgust's color to be brown

___

**Mar. 28**

Attendance
* Everyone

* Discussed what we did last week

Requirements and Concerns
* q/a with marking rubric
* video is 5 mins, can't be used for demo, requires voice over
* should show off the good stuff 
* presentation is 10 minutes, next Tuesday
* couple of mins at the end for the question 
* participate in questions for other groups
* all TAs + prof will be grading for average mark
* can use laptop/lab computer 
* if you have apk built, can launch the emulator without android studio
* repeat info, say what you're doing, where you're at, etc.
* individual marks will be determined by this stuff
