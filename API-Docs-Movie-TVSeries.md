- Get API Key https://www.themoviedb.org/
- Docs https://developers.themoviedb.org/3/getting-started/introduction

### Get list of all movie ids
* `http://files.tmdb.org/p/exports/movie_ids_DAY_MONTH_2023.json.gz`

### Get list of all TV ids
* `http://files.tmdb.org/p/exports/tv_series_ids_DAY_MONTH_2023.json.gz`

### Get list of all keyword ids
* `http://files.tmdb.org/p/exports/keyword_ids_DAY_MONTH_2023.json.gz`

---

### Details
#### Get details of the movie
* `https://api.themoviedb.org/3/movie/MOVIE_ID?api_key=API_KEY&language=en-US`

#### Get details of the tv series
* `https://api.themoviedb.org/3/tv/TV_ID?api_key=API_KEY&language=en-US`

---

### IMDB Score
#### Get IMDB Score of the movie
1. Get IMDB ID `https://api.themoviedb.org/3/movie/MOVIE_ID/external_ids?api_key=API_KEY`
2. Get IMDB Score `https://imdb-api.com/en/API/Title/API_KEY/IMDB_ID/Ratings`

#### Get IMDB Score of the tv series
1. Get IMDB ID `https://api.themoviedb.org/3/tv/TV_ID/external_ids?api_key=API_KEY`
2. Get IMDB Score `https://imdb-api.com/en/API/Title/API_KEY/IMDB_ID/Ratings`

---

### Genres
#### Get list of all genres for movie
* `https://api.themoviedb.org/3/genre/movie/list?api_key=API_KEY&language=en-US`

#### Get list of all genres for tv
* `https://api.themoviedb.org/3/genre/tv/list?api_key=API_KEY&language=en-US`

---

### Reviews
#### Get reviews of the movie
* `https://api.themoviedb.org/3/movie/MOVIE_ID/reviews?api_key=API_KEY&language=en-US&page=PAGE_NUM`

#### Get reviews of the tv series
* `https://api.themoviedb.org/3/tv/TV_ID/reviews?api_key=API_KEY&language=en-US&page=PAGE_NUM`

### Streaming Platforms
#### Get platforms of the movie
* `https://api.themoviedb.org/3/movie/MOVIE_ID/watch/providers?api_key=API_KEY&language=en-US`

---

### Recommendation
#### Get recommendation of the movie
* `https://api.themoviedb.org/3/movie/TV_ID/recommendations?api_key=API_KEY&language=en-US&page=PAGE_NUM`

#### Get recommendation of the tv series
* `https://api.themoviedb.org/3/tv/TV_ID/recommendations?api_key=API_KEY&language=en-US&page=PAGE_NUM`

### Model

```
id
titleOriginal
titleEn
description
imageURL
smallImageURL
status
imdbID
productionCompanies (List of (logo, name, originCountry))
releaseDate
genres (List of genre(id, name))
streaming { countryCode, List of streaming (logo, name), List of buy (logo, name), List of rent (logo, name)}
```
