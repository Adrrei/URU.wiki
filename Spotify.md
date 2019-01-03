# Spotify API

The [Spotify project](http://uru.no/Spotify) uses the [Spotify Web API](https://developer.spotify.com/documentation/web-api/) to return JSON metadata about my most curated [playlist](https://open.spotify.com/user/11157411586/playlist/7ssZYYankNsiAfeyPATtXe?si=6QznsG7cSNqlNM5X830P1Q).

In short, it displays the:
* Number of songs
* Hours of music
* Latest addition
* Genres with count
* Favorites
* Top artists

## Implementation

Perhaps more interesting than the content is the source code. Following are some of the key implementation details.

AJAX requests for (almost) every single page element, which makes the page load instantly instead of waiting for the server to complete every single request before passing the data to the client.

The [HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=netframework-4.7.2) is reused, instead of disposing it after each request.

Once an access token has been obtained, it is stored locally on the client and reused as long as it is still valid, otherwise a new token is requested.

A single method for creating the correct endpoints for any given method based on the given parameters, instead of separating the endpoints in each method performing the queries. For now, I believe this keeps the code slightly more organized, but input is always appreciated!

Chaining asynchronous requests. The Spotify API does not (yet) return a playlist's playtime, but it does return the milliseconds for each individual track. Also, since only 100 tracks can be obtained with a single query, I had to make 13 (for 1300 songs) individual requests to calculate the hours of music in the playlist. Chaining the requests together using the same HttpClient and the same access token sped up this process significantly, from multiple seconds to well under a second.

Caching data. Since the playlist is at most updated once a day, I decided to cache what could be cached, i.e. the genres, top artists, number of songs, and hours of music, for three hours. I take advantage of the local storage in order to verify whether new requests should be made.

Mapping JSON properties to members for various classes, in order to work with objects instead of a JSON.