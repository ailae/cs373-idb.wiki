# RESTful API Design

All of our APIs are GET, and take in optional parameters to better tailor the response toward what you are looking for. Want a specific artist? Send in the artist's name. Want all the artists? Just don't specify the artist's name and you'll get a comprehensive list of all the artist's names.

# Endpoints
Our available GET endpoints:
* /songs/
* /songs/?song_name={string}
* /songs/?artist_name={string}
* /artists/
* /artists/?artist_name={string}
* /years/
* /years/?year={int}
* /genres/
* /genres/?genre_name={string}

### /songs/

This API returns a list of strings representing the song's name.

### /songs/?song_name={string}

This API takes in a song's name, a string, and returns a JSON object for that song.

### /songs/?artist_name={string}

This API takes in an artist's name, a string, and returns a list of song names for that artist.

### /artists/

This API returns a list of strings representing the artist's name.

### /artists/?artist_name={string}

This API takes in an artist's name, a string, and returns a JSON object for that artist.

### /years/

This API returns a list of ints representing the years available in the database.

### /years/?year={int}

This API takes in a year, an int, and returns a JSON object for that year.

### /genres/

This API returns a list of strings representing the name of the genres.

### /genres/?genre_name={string}

This API takes in a genre name, a string, and returns a JSON object for that genre.

# Example