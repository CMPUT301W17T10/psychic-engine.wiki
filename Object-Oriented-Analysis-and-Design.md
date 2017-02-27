UML Planning ... (replace with image)
MVC: <br>
(?) 'Controller' is link between participant and system <br>
(?) 'View' Representation of a 'Model' <br>
(?) 'Model' Information about objects <br>

**Class**: DatabaseManager **Model(?)** <br>
>Connect to adding a new account
>Connect to SingleParticipant (to pull data from database)
>(?) Method output below
> -filePath: String <br>
> -builder: GsonBuilder <br>
> -gson: Gson <br>
> -fileOutputStream: FileOutputStream <br>
<br>
> +saveParticipant() <br>
> +loadParticipant() <br>
> +searchParticipant() <br>

**Class**: SingleParticipant **Model** <br>
> +participant: Participant
> +getters(): void
> +setters(): void

**Class**: Participant **Model** <br>
> +moodHistory (MoodHistoryList) - List of past personal mood events <br>
> +moodFollowing - List of mood events that participant is following <br>
> +pendingMoodFollow - List of pending requests for mood following <br>

 **Class**: MoodHistoryList **Model** <br>
Aggregation to Participant
> +moodHistory: ArrayList(MoodEvent) <br>
<br>
> +getters(): void <br>
> +setters(): void <br>

**Class**: MoodEvent **Model** <br>
Aggregation to MoodHistoryList <br>
(?) Is the trigger similar to the reason for a mood event - Swap between trigger and photograph depending on T/F <br>
> +date: Date <br>
> +time: Time <br>
> +state: (Mood) <br>
> +situation: String <br>
> +reasonByPhotograph: Boolean <br>
> +trigger: String <br>
> +photograph: (Photograph) <br>
<br>
> +getters(): Void <br>
> +setters(): Void <br>

**Class**: Photograph **Model** <br>
Aggregation to MoodEvent <br>
> -BYTE: 65536 <br>
> +limitSize: Boolean <br>
> <br>
> +getImage() <br>
> +setImage() <br>
> +deleteImage() <br>

**Class**: Mood **Model** <br> 
Aggregation to MoodEvent <br>
(?) String to return the types of mood: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.
(?) Clickable emoticons to indicate the mood
> state: String
<br>
> +update()

![UML](http://i.imgur.com/9YFkdr3.png)

Right click on the image and select "Open image in new tab" for a higher resolution image or visit the link below

[Psychic engine UML](http://i.imgur.com/9YFkdr3.png)
