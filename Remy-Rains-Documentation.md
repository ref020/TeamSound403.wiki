# Task: To create a view in the app's recognized songs page where users can see a list of songs by the Artist.
***
### **Important Note: Each step is assuming GeniusAPI has already been established within the code**

## Searching Genius for "songsByArtist"
> To get a list of songs by the recognized artist, I first had to create a new file called "GeniusService.kt" placed within the same folder as "GeniusApi.kt" to ensure it had access to GeniusAPI. This file contains a singular function called "getSongsByArtist" that:
> 1. Calls 'GeniusApi.search(artistName)' to search Genius for songs by that Artist. This will return a JSON file containing the raw data of the songs.
> 2. Converts the JSON into objects Kotlin can actually read using GSON.
> 3. Sends the list through a '.filter' to ensure each song is from the desired artist. This filter is not case sensitive.
> 4. Uses '.map' to change the list from containing all data (i.e. Artist, Song, Album etc.) to only the song name.
> 5. Cuts the list down to only 5 songs.
> 6. Returns the cleaned up list of "songs".
>
> In order to run this without interrupting the main program, a function called "fetchRelatedSongs" was created within "IdentifyViewModel.kt". This calls "getSongsByArtist" as a background thread using 'viewModelScope.launch' and creates the "songs" variable used to create and display the buttons. 

## Converting JSON to readable objects using GSON
> To convert the JSON data, I had to create a new file called "GeniusModels.kt". This creates a structure that allows GSON to map the JSON data into objects that can be used by Kotlin. For example, JSON will return items such as "response", "hits", and "primary_artist.name". "GeniusModels" takes that information and maps it to "GeniusSearchResponse.response", "GeniusHits.hits", and "GeniusSong.primary_artist.name" such that they can later be called and used. 

## Creating the buttons
> Once the list of songs is retrieved and changed into a readable format, the app must make a button for each song on the list. To do this, "musicActivity.kt" calls for the list created in "fetchRelatedSongs" and goes into a loop that looks at each song individually and creates a material button in the same way the "spotifyMaterialButton" is created. Each button is labelled with the name of the song and then added into the "geniusSongsContainer". The reason I created each button the same way as the "spotifyMaterialButton" was to ensure that each button can be pressed to take the user from Audire to a Spotify search for that song.

## Displaying the Songs
> In order to display the list of songs I first had to add 1 new view and 1 new container to the musicActivity.xml file. The created view, "geniusSongsTitle", is a short one whose only purpose is to display the words "More songs by Artist". This is set to position itself to the bottom of the "lyricsBodyTextView" such that it appears right after the lyrics end. The container's, "geniusSongsContainer",  purpose is to hold the 5 material buttons that take the user to Spotify. The container is set to position itself to the bottom of the the previous view, "GeniusSongsTitle", ensuring there is no overlay between the views. 