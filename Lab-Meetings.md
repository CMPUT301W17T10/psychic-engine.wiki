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

