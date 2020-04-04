### Testing Locally
I depended on Serveo.Net for local testing. I wrote a script that would deploy my app locally using serveo to create a public domain that would tunnel to my localhost. It was snappy. It was nice. But, unfortunately, those days are gone. (At least for now.) Serveo shut down because of security issues (oops!).

So I have to find a work around. The best I have is getting a bearer token manually by putting this in the browser:
```
https://accounts.spotify.com/authorize?client_id=duhyourspotifyclientid&redirect_uri=https%3A%2F%2Flocalhost%3A5000&scope=streaming%2Cuser-read-playback-state%2Cuser-read-email%2Cuser-read-private%2Cplaylist-modify-public&response_type=token
```
This should also be easy to scriptify with curl.

### Spotify Redirect Fails
If error says:
> INVALID_CLIENT: Invalid redirect URI

Make sure to register redirect URLs at the [Spotify Developer console](https://developer.spotify.com/).

### Running Tests
Running all tests:  
`python run_tests.py`

Running a test suite/class:  
`python run_tests.py TestServer`

Running a single test:  
`python run_tests.py TestServer.test_get_similar_song_returns_spotify_uri`

### Relying on Tunnel Forwarding
Serveo was great for local testing but unfortunately it has been down for several months in 2019. What's worse, `ngrok`'s free plan is not really a good alternative because the domain changes every time: this implies manual copy + pasting (instead of running a single, automated script) *and* manually whitelisting the new, randomly-generated domain on the Spotify developer console.

So I have to find an alternative for local development that allowed for quick testing.