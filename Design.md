# RESTful API Design

Our APIs follow the RESTful standard of return a dictionary with a result dictionary that contains the result of the API call and a success boolean that indicates whether or not the API call was a success. All of our API calls use the GET HTTP Method because we only want people to be able to read the data and not modify it. Our four core API URLs: /songs, /artists, /years, and /genres return an abridged version of all of the data for that model in our database. You have the ability to send in an optional parameter, appending ?key=value (ie ?artist_name=Drake), to get a specific element from our database in more detail than the general API. Want a specific artist? Send in the artist's name to the /artists endpoint to get the full data model for that artist. Want all the artists? Just don't specify the artist's name for the /artists endpoint and you'll get a comprehensive list of all the artist's names we have in the database.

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

# Database Documentation

The database contains four models:
* Artist
* Year
* Song
* Genre

##Artist
    Database model of table 'Artist', which stores:
        name: the name of the artist
        num_followers: the number of followers this artist has on Spotify
        artist_id: Spotify ID of the artist (PRIMARY KEY)
        image_url: a link to the artist's picture on Spotify
        popularity: the popularity of the artist (as measured by Spotify)
        charted_songs: all of the artist's songs we have in our database
        genres: all of the genres the artist is associated with
##Year
    Database model of table 'Year', which stores:
        year: the year's number (PRIMARY KEY)
        top_album_name: the name of the top album
        top_album_id: the Spotify id of the top album
        top_genre_name: the name of the genre of the year's top album (FOREIGN KEY)
        top_album_artist_id: the id of the artist who made the top album (FOREIGN KEY)
        top_genre: the genre of the year's top album
        top_songs: The top 100 songs of that year
##Song
    Database model of table 'Song' which stores each song's:
        song_id: a string containing the song's Spotify ID (PRIMARY KEY)
        song_name: the name of the song
        artist_name: artist who made the song
        artist_id: the id of the artist who made the song (FOREIGN KEY)
        album_name: album the song comes from
        explict: true if the song is explicit, false if it is not
        popularity: the popularity of the song (from Spotify)
        years_charted: years in which this song was in the top chart
        artist: the object of the artist who made the song
##Genre
    Database model of table 'Genre' which has:
        name: genre's name (PRIMARY KEY)
        description: genre's description
        years_on_top: all of the years in which this genre was the top genre
        artists: all of the artists who have been associated with this genre
        related_genres: all of the genres that have been associated with this
        genre

## Association Tables
The database contains three association tables:
* ARTISTS_GENRES_ASSOCIATION
* RELATED_GENRES_ASSOCIATION
* Years Songs Association

### ARTISTS_GENRES_ASSOCIATION
This is a many to many association between Artists and Genres. This table contains two foreign keys: Genre.name and Artist.artist_id

### RELATED_GENRES_ASSOCIATION
This is a many to many association between Genres and their related genres. This table contains two foreign keys: Genre.name and Genre.name

### Years Songs Association
This is a many to many association between Years and Songs. This also contains a data field for the rank that each song held in the respective year. This table contains two keys and an integer: year_num, song_id, and rank