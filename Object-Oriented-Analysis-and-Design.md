UML Planning ... (replace with image)

(1) **Class**: Participant **Model** <br>
> +moodHistory (MoodHistoryList) - List of past personal mood events <br>
> +moodFollowing - List of mood events that participant is following <br>
> +pendingMoodFollow - List of pending requests for mood following <br>

(2) **Class**: MoodHistoryList **Model** <br>
Aggregation to Participant
> +moodHistory: ArrayList(MoodEvent) <br>
<br>
> +getters(): void <br>
> +setters(): void <br>

(3) **Class**: MoodEvent **Model** <br>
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

(4) **Class**: Photograph **Model** <br>
Aggregation to MoodEvent <br>
> -BYTE: 65536 <br>
> +limitSize: Boolean <br>
> <br>
> +getImage() <br>
> +setImage() <br>
> +deleteImage() <br>

(5) **Class**: Mood **Model** <br> 
Aggregation to MoodEvent <br>
(?) String to return the types of mood: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.
(?) Clickable emoticons to indicate the mood
> state: String
<br>
> +update()

