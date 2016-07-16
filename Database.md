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

# Process for loading the database
To load the Songs into the database we used a scraper to read the top 100 songs for each year from 1990-2015 and output it to a table. We then wrote a python script to read that table and make a RESTful API request for every song name, with the artist, to the Spotify API to which we then turned the data we wanted into a JSON object. We ran through the array in the JSON object to get each of the song dictionaries and built a Song object from that dictionary and loaded it into the database. We then wrote a python script that went through all of our songs and put the artist id into a set and then iterated through the set and made a Spotify API call for each of the artist's ids to get the artist information and repeated the process from Songs to get it into the database. The titles in the top 100 table and our songs.txt were sometimes formatted differently, so we had to use fuzzy string matching from the Fuzzywuzzy python module in order to get all the data we could. The years data was built from combinations of the songs and artists information. The genres was a little more tricky. We built a set of genres from the songs information and queried Wikipedia to get the descriptions and repeated the process above to load the database.