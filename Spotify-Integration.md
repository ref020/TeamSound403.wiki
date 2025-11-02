# Task 1: Be able to create a playlist including all user "liked" songs on Audire
***

## Integrating Spotify API
> To integrate Spotify API I first had to get both a Client ID and Client Secret. For this, I went to the Spotify Developers page, ```https://developer.spotify.com1``` and had to log-in using an existing Spotify account (does not need to be premium). I then had to register Audire as an app and was given the needed information. 

>    *** For the next step it is important to note that as of now, the API is specifically set to my account ***
>    Next, I needed to get a refresh token to consistently access Spotify. For this, I first changed the redirect uri for Audire on the Spotify Developers page to ```https://oauth.pstmn.io/v1/callback```. Then, I went to ```https://oauth.pstmn.io/v1/callback``` and input the prompted information. After this I was given a refresh token specific to my account and Audire.

>    I then created a file called ```SpotifyAuth.kt``` and put in the Client Id, Client Secret, and Refresh Token I gathered as constants within the file. The constants ```TOKEN_URL = "https://accounts.spotify.com/api/token"``` and ```API_BASE_URL = "https://api.spotify.com/v1"``` were also added in during this. 

>    The function ```getAccessToken()``` was created to use the Client Id / Secret and the Refresh Token so that anytime the app tries to access Spotify, an access token is acquired as each one only lasts about an hour. 

>    After this was all done, I could now work within Spotify from Audire, albeit only within my account.

## Making and editing playlists
> In order to make playlist I first had to create a new file called ```SpotifyPlaylists.kt```. This file includes all of the functions needed to: check if there is an existing playlist, create a playlist, add a track to the playlist, and remove a track from the playlist.

> Then, in ```MainActivity.kt``` I added a ```lifecycleScope.launch``` within the ```onCreate``` function that sends a request to ```doesPlaylistExist``` using the variable ```savedPlaylistId``` to check if the playlist already exists within Spotify. If it does not exist, it uses ```createPlaylist```, names the playlist ```Audire Songs```, and saves the playlistId to preferences to ensure this value would be saved even if the app were to be closed.

> The function ```doesPlaylistExist``` takes in the playlistId and searches through every playlist within the Spotify account to see if any playlist within it matches the playlistId. 

> ```createPlaylist``` takes in the playlistName and the boolean isPublic, then builds the playlist. Something I discovered while doing this is that if isPublic is set to false, Audire will not be able to add or remove songs from the playlist.

> I then worked within ```HistoryViewModel.kt```, editing the functions ```like``` and ```unlike```. These were changed so that every time a song is liked, it calls ```addTrackToPlaylist``` and when it is unliked, it calls ```removeTrackFromPlaylist```. Something I found interesting while doing this is that Spotify cannot add or remove tracks based on the name of the song, but rather with a song uri. To get this I created the function ```getSongUri``` within ```SpotifyPlaylist.kt```. This function takes in the songName, artistName, and albumName and returns the song uri. When testing I found that if only the songName were included, it has a tendency to reuturn the uri of a different song entirely, so artistName and albumName must be included. I also found it to have issues with songs that include ```(feat. artist)``` and even singles, so before it retrieves a uri the songName is passed through the ```normalize``` function which strips it down to just the name of the song. Both ```addTrackToPlaylist``` and ```removeTrackFromPlaylist``` follow this path, the only difference between the two is that ```removeTrackFromPlaylist``` uses ```.delete()``` instead of ```.post()```.

# Task 2: Take user directly to Spotify song page and not just a search for the song 

> Originally, Audire took the user to a Spotify search with the song name when the ```Spotify``` or ```More Songs By Artist``` buttons (within ```MusicActivity.kt```) were pressed. To get it to take the user directly to song instead, it was as simple as changing the ```Intent.search``` to ```Intent.ACTION_VIEW``` using the trackUri instead of the song name. This takes the user directly to the song within its respective album and even begins playing the song. 