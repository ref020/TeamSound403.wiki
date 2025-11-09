# Task: Allow the user to sign in to their personal Spotify account
***

## Adding a "login" screen
> To add a login screen I had to create a new .xml file in the layout folder. This file, ```activity_spotify_login.xml``` is a minimal screen that just displays the text "Login with Spotify" and a button that also reads "Login with Spotify". 

## Logging into Spotify and acquiring the needed keys
> I then had to create the activity file ```SpotifyLoginActivity.kt``` that includes the functions: ```startSpotifyLogin```, ```getEncryptedPrefs```, ```saveTokens```, and ```handleSpotifyRedirect```. This activity will be called within ```MainActivity.kt``` ONLY if there are no current accessToken and refreshToken saves.

> Once the "Login with Spotify button is pressed, ```startSpotifyLogin``` redirects the user to the Spotify authorization page to login and gain access to edit the account, then to the redirect page Audire is connected to, ```audire://spotify-auth``` and back to the Audire main screen once done. 

> It will then call ```SpotifyAuth.exchangeCodeForTokens``` using the code gained through login to get the access_token and refresh_token used to edit the account and regain the access_token respectively. It will save these tokens using ```saveTokens()``` and android's ```EncryptedSharedPreferences```.

> Next, it calls ```SpotifyAuth.getCurrentUserProfile``` and ```SpotifyPlaylists.doesPlaylistExist``` to search through all playlists in the account ad check to see if it holds the "Audire Songs" playlist. If it does not, it will create a new one and save the playlistId. One issue I ran into here was the playlistId would be saved across ALL accounts. Since Spotify creates a unique playlistId for every playlist, I ran into the problem of creating multiple "Audire Songs" playlist in one account when logging-in back and forth because the new ```savedPlaylistId``` would not match the one in the account. To fix this I changed it from just saving the playlistId to saving the playlistId along with the userId, essentially creating a small database.

> I then added a new button to the ```SettingsActivity.kt``` file that will allow the user to "Logout" of the current Spotify account. This calls ```SpotifyAuth.clearTokens``` clearing the both the access and refresh tokens and again calling the ```SpotifyLoginActivity```. An issue I ran into here was that while it would technically call the activity, because it was within an ```onCreate``` function, it would not actually do anything and instead crash the app. To fix this I added in an ```onNewIntent``` function to ```SpotifyLoginActivity``` that ```SettingsActivity``` calls instead. 

## Adding "Liked" songs not only to the "Audire Songs" playlist, but also to Spotify's own "Liked" songs
> To do this, I created a new file called ```SpotifyLikeSong.kt``` that holds the functions: ```likeSong```, ```unlikeSong```, ```searchTackUri```, ```normalize```, and ```isSongLiked```. The functions ```searchTrackUri``` and ```normalize``` are the same as the ones within ```SpotifyPlaylists```.

> Both ```likeSong``` and ```unlikeSong``` work by finding the trackUri, calling ```isSongLiked``` which searches through all liked songs looking for a matching uri, if none is found it uses ```.put``` to add the songs to ```.url("https://api.spotify.com/v1/me/tracks")``` (the url for liked songs).

> In ```HistoryViewModel.kt```, I only had to add one line of code to both the ```like``` and ```unlike``` functions that call the ```likeSong``` and ```unlikeSong``` function in ```SpotifyLikeSong.kt``` respectively.

> While doing this I found an issue in the previous ```normalize``` function. Originally it would take out ALL special characters within the songName so that things such as "(Feat. artist)" would not interfere with the searching of the trackUri. The issue appeared when songs that had explicit names came. With songs like that, ShazamApi would replace the explicit words with ```***``` and the normalize function would remove those, sending only part of the songName to ```searchTrackUri```. TO fix this I just added in ```*``` to the regex expression so that it would not get replaced.

## Important Note:
> Because the user can now login to Spotify with different accounts, every function that calls SpotifyApi had to have the new variable ```Context```
added into it. This means I had to change all functions within ```SpotifyAuth.kt``` and ```SpotifyPlaylists.kt``` to fit in this new variable.