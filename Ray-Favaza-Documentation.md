# Task: To create a view in the app's recognized song page where users can see the lyrics of the song that was just recognized.
***

## Linking Genius API
> Genius API was used to retrieve the song's lyrics

To link Genius API, I had to request a client access token by providing links to the project. This access token is stored in the "secrets" section of the project repository, and in the build.gradle.kts file. In that build config file, the line `BuildConfig = true` was added. If this line is not included in the application's config settings, the application will not recognize the access token for use.

After storing the access token, a new package called genius was created with a single Kotlin class file called GeniusApi.kt. The class holds a search function that takes in a string as a parameter called query. The function constructs a string called url for the search of the song, then creates an HTTP request using the access token, and returns the metadata of top search result of that url as a string.

## Handling the search
> One issue I ran into with searching for a song was that initially only the title would be searched. Under this method, if a song shares the same name as a more popular song, the search will return the more popular of the two songs. This issue was solved by changing the call of the search function to:
`GeniusApi.search("${music.title} ${music.artists}")`
allowing us to narrow the search to the correct song. 

## Scraping the lyrics from the accessed metadata
>A new class file was created called LyricsScraper.kt. This file holds a single suspended function called "getLyricsFromGenius" which takes in the metadata from the search as a parameter. The function first uses a Json parser to get the first instance of a url from the metadata, then passes that url into a Jsoup call, allowing the function to access the html source code of the url. The lyrics on the website are retrieved as raw html code. All html tags are stripped from the raw code, and the string is passed through a formatting function.

## Formatting the lyrics
>Lyrics formatting is handled in a new kotlin class file caleed LyricsFromatter.kt. It holds a function called makePretty, which takes in a string of raw lyrics, removes the initial "Contributors" header, replaces structural tags such as [verse] and [chorus], replacing them with bold, properly spaced text, and trims leading and trailing whitespace for final output. the formatted lyrics are returned as a string to the calling function.

## Displaying lyrics in app
>To display the lyrics in the app, I had to use coroutines to get the lyrics in the background while the song is being retrieved. A binding was set up for a lyricsTitleTextView and a lyricsBodyTextView. First, the song is recognized by the app, opening the song's page. A music object is stored with all detected attributes of the detected song (initial app functionality). This data is used to call the GeniusApi.search() function, and store that result in a variable called songLyricUrl. That variable is then passed into LyricsScraper.getLyricsFromGenius(); the result is stored in a variable called songLyric. Both the lyricsTitleTextView and the lyricsBodyTextView are set to visible, and the lyricsBodyTextView attribute "text" is set to the variable songLyric.