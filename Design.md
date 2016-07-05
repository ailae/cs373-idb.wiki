# RESTful API Design

All of our APIs are GET, and take in optional parameters to better tailor the response toward what you are looking for. Want a specific artist? Send in the artist's name. Want all the artists? Just don't specify the artist's name and you'll get a comprehensive list of all the artist's names.

[Models UML Diagram](https://github.com/ailae/cs373-idb/blob/master/UML.pdf)

# Endpoints
Our available GET endpoints:
* /songs
* /songs?song_name={string}
* /songs?artist_name={string}
* /artists
* /artists?artist_name={string}
* /years
* /years?year={int}
* /genres
* /genres?genre_name={string}

### /songs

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

### /songs?song_name={string}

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

### /songs?artist_name={string}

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

### /artists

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

### /artists?artist_name={string}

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

### /years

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

### /years?year={int}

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

### /genres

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

### /genres?genre_name={string}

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