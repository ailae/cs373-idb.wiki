# RESTful API Design

Our APIs follow the RESTful standard of return a dictionary with a result dictionary that contains the result of the API call and a success boolean that indicates whether or not the API call was a success. All of our API calls use the GET HTTP Method because we only want people to be able to read the data and not modify it. Our four core API URLs: /songs, /artists, /years, and /genres return an abridged version of all of the data for that model in our database. You have the ability to send in an optional parameter, appending ?key=value (ie ?artist_name=Drake), to get a specific element from our database in more detail than the general API. Want a specific artist? Send in the artist's name to the /artists endpoint to get the full data model for that artist. Want all the artists? Just don't specify the artist's name for the /artists endpoint and you'll get a comprehensive list of all the artist's names we have in the database.

[Models UML Diagram](https://github.com/ailae/cs373-idb/blob/master/UML.pdf)

# Endpoints
Our available GET endpoints for the base URL sweetify.me:
* /api/songs
* /api/songs?song_name={string}
* /api/songs?artist_name={string}
* /api/api/artists
* /api/artists?artist_name={string}
* /api/api/years
* /api/years?year={int}
* /api/genres
* /api/genres?genre_name={string}

### /api/songs

This API returns a list of strings representing the song's name.

    {
        "result": {
            "songs": [
                "One Dance",
                "Single Ladies",
                "Survivor"
            ],
        }
        "success": true
    }

### /api/songs?song_name={string}

This API takes in a song's name, a string, and returns a JSON object for that song.

    {
        "result": {
            "song_name":"One Dance"
            "album": "Views",
            "artist": "Drake",
            "explicit": true,
            "popularity": "75"
        }
        "success": true
    }

### /api/songs?artist_name={string}

This API takes in an artist's name, a string, and returns a list of song names for that artist.

    {
        "result": {
            "artist": "Drake"
            "songs": [
                {
                    "song_name": "One Dance" 
                    "album": "Views",
                    "artist": "Drake",
                    "explicit": true,
                    "popularity": "75"
                },
                {
                    "song_name": "Hello"
                    "album": "Views",
                    "artist": "Drake",
                    "explicit": true,
                    "popularity": "50"
                }
            ],
        }
        "success": true
    }

### /api/artists

This API returns a list of strings representing the artist's name.

    {
        "result": {
            "artists": [
                "Drake",
                "Beyonce"
            ],
        }
        "success": true
    }

### /api/artists?artist_name={string}

This API takes in an artist's name, a string, and returns a JSON object for that artist.

    {
        "result": {
            "artist": "Drake"
            "genre": "Rap",
            "popularity": "50",
            "top_tracks": [
                "One Dance",
                "Too Good",
                "Controlla"
            ],
            "img_url": "https://www.google.com/search?q=drake"
        }
        "success": true
    }

### /api/years

This API returns a list of ints representing the years available in the database.

    {
        "result": {
            "years": [
                2000,
                2001,
                2002
            ],
        }
        "success": true
    }

### /api/years?year={int}

This API takes in a year, an int, and returns a JSON object for that year.

    {
        "result": {
            "year": 2016,
            "top_song": "One Dance",
            "top_song_genre": "Rap",
            "top_artist": "Drake",
            "top_album": "Views"
        }
        "success": true
    }

### /api/genres

This API returns a list of strings representing the name of the genres.

    {
        "result": {
            "genres": [
                "Alternative",
                "Rock",
                "Hip Hop"
            ],
        }
        "success": true
    }

### /api/genres?genre_name={string}

This API takes in a genre name, a string, and returns a JSON object for that genre.

    {
        "result": {
            "genre": "Electro house",
            "years_top_song": [
                2012,
                2000
             ],
            "artists": [
                "Benny Benassi",
                "Skrillex"
            ],
            "description": "Electro house is a form of hous music characterized by a prominent bassline and/or kick drum.",
            "related_genres": [
                "House",
                "Electro"
            ],
        }
        "success": true
    }
