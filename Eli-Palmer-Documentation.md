# Task: To create a download button which downloads songs off of youtube onto the local device.

## Creating the download button
For this I pretty much copied the original code and xml for the youtube button, then edited as needed in the MusicActivity.kt and activity_music.xmlk files respectfully. I used google's website of open source icons and subbed that in for the icon drawable named "baseline_file_download_24.xml", then for the background of the button I just copied from the the search button. When the user clicks the download button it calls the "downloadMP3FromServer" function in MusicActivity.kt, where everything else is handled from here on out (besides python server).

## Getting search parameters from an identified song and making server request
The search parameters were pretty straightforward, as the MusicActivity.kt file in the original code actually has a class variable of "music.title". The server request was a bit trickier, as I have never really done anything like it before. I just used OkHttp and made a simple request, which sends json with only the "music.title" value of the current identified song to the url "http://10.0.2.2:5000/api/download" (local host of the machine emulating the android device) for the python server to handle the actual download.



## Creating the download server
To handle the download of music, I created a simple flask server which uses yt-dlp, a python script, to download music off of youtube. The server just uses the song name in the json request sent by the app to search youtube for the song and download, as I just wanted to keep it simple. This download is saved in a temp directory and transmitted back to the device running the app. Most of my issues in creation were handling where the file would be downloaded on the server, as I was having some issues with Windows file formats initially. I was also having some issues with the exact yt-dlp parameters to use, as youtube was not letting the script access the website until the inclusion of cookies to bypass it.

## Saving to the local device
This was kind of a hassle. As is stands, the files are only accessible via the file manager within android studio. This is for a couple reasons, as my feature is very experimental and not really a thing at this scale, so I decided it probably wasn't worth the effort of actually being able to access the file on the VM, as recent versions of android make this frankly unnecessarily complicated.

If the server side download was actually successful, the file is saved locally to the app, with the "fileName" being sanitized of special characters as android does not allow them and a "file" being opened locally in the app for the download to be stored to. The main issue I was having was the actual network code, not because it was hard, but because of issues with context in Kotlin I was having. The code just copies the byteStream from the server and saves it locally.

# Task: To create a YouTube miniplayer to be displayed once a song is recognized.

## Getting the YouTube videoId from the Music class
This was much harder than we originally anticipated, taking up the largest amount of time of anything I did this sprint. The Music class already present does not have any direct YouTube integration or URL's, so I had to find a way to get a direct YouTube link for recognized songs. This was done by using the YouTube Data api, which took a while to get integrated mainly do to how awful the google console was running on my end. In MusicActivity.kt, the url is obtained with "val url = YouTubeUrlService.getYoutubeUrl(query, apiKey)", where "query" is just a tuple of the Music class' title and artist, passed on to YouTubeUrlService.kt which handles the specifications for the web request. If a url is successfully found for the song by the api, it is then parsed to just get the videoId (for example "dQw4w9WgXcQ" from https://www.youtube.com/watch?v=dQw4w9WgXcQ) from, as the miniplayer I decided to use needs only the videoId.

## Displaying the YouTube miniplayer
This wasn't bad at all, once I found out the best way to approach it. After a lot of research, I decided on using https://github.com/PierfrancescoSoffritti/android-youtube-player, as google's official options are either extremely deprecated or needlessly complicated for what we needed. In MusicActivity.kt, once the videoId is successfully filtered from the URL, a dispatcher is created to handle the miniplayer, with the most important line being youTubePlayer.cueVideo(videoId, 0f), which just cue's to video be played when the user clicks on it. Besides that, to actually display the miniplayer just required the specific use of "<com.pierfrancescosoffritti.androidyoutubeplayer.core.player.views.YouTubePlayerView" in the activity_music.xml, where it was placed right below the search, YouTube, and Spotify buttons.

# Task: To separate the lyrics from the rest of the information displayed once a song is recognized on a different tab.
I did not technically do this. When we were originally talking about the feature, the main goal was to somehow unclutter the page displayed once a song is recognized, as the features we had added (especially the lyrics) had made it very difficult to navigate. In the process of trying to implement the tabs, I decided it was not the most practical solution as I would have to refactor large amounts of code, including my teammates code, when what was really needed was to just somehow reduce the overall space taken up by the lyrics. I chose to fix this by just implementing a nested scroll view in activity_music.xml, which was simple and effective.

## Converting the lyrics to a nested scroll view
This was stupid simple. The only real thing of note was just getting both the "Lyrics" title and the actual lyrics to reside within the same NestedScrollView to not have lyrics overlap with the title, as previously they were separate TextViews. This was just done with "<androidx.core.widget.NestedScrollView".

# Task: To edit some of the MusicActivity UI to better align and add a background effect for the lyrics.
This was intentionally small in scope do to it being our third sprint and only having a week amidst finals. Originally I was planning on maybe adding more color themes to the app, but that is actually somewhat out of the reasonable scope for this sprint as the way it's done in the app already only applies for light/dark/system themes (specific colors are not an option at all with the Android API being used). 
The most significant thing is probably the drawable box_background.xml I made to be used as the background for the lyrics, which just used the "android:shape="rectangle"". I also decided to use colors that somewhat matched the dark blue theme we already have, with the "#7EA2C2" being a light blue (the background) and "#4c5e8b" being a dark blue (the border) matching the exact hex of some of the buttons. As far as the lyrics go, I also added a larger "buffer" area between it and the miniplayer for spacing purposes.
Besides that, the other changes were all just trying to match the alignments on some of the features we made, that usually being just adding an 8dp left and right margin to each. 




