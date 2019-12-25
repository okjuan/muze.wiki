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