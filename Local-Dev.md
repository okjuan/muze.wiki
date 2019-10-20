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