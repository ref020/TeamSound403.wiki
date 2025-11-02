# Task 1: Be able to create a playlist including all user "liked" songs on Audire
***

## Integrating Spotify API
> To integrate Spotify API I first had to get both a Client ID and Client Secret. For this, I went to the Spotify Developers page, ```https://developer.spotify.com1``` and had to log-in using an existing Spotify account (does not need to be premium). I then had to register Audire as an app and was given the needed information. 

>    *** For the next step it is important to note that as of now, the API is specifically set to my account ***
>    Next, I needed to get a refresh token to consistently access Spotify. For this, I first changed the redirect uri for Audire on the Spotify Developers page to ```https://oauth.pstmn.io/v1/callback```. Then, I went to ```https://oauth.pstmn.io/v1/callback``` and input the prompted information. After this I was given a refresh token specific to my account and Audire.

>    I then created a file called ```SpotifyAuth.kt``` and put in the Client Id, Client Secret, and Refresh Token I gathered as constants within the file. The constants ```TOKEN_URL = "https://accounts.spotify.com/api/token"``` and ```API_BASE_URL = "https://api.spotify.com/v1"``` were also added in during this. 

>    The function ```getAccessToken()``` was created to use the Client Id / Secret and the Refresh Token so that anytime the app tries to access Spotify, an access token is acquired as each one only lasts about an hour. 

>    After this was all done, I could now work within Spotify from Audire, albeit only within my account.

# Task 2: Take user directly to Spotify song page and not just a search for the song 