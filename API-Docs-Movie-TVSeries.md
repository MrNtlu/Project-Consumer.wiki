- Get API Key https://www.themoviedb.org/
- Docs https://developers.themoviedb.org/3/getting-started/introduction

### Get list of all movie ids
* `http://files.tmdb.org/p/exports/movie_ids_MONTH_DAY_2023.json.gz`

### Get list of all TV ids
* `http://files.tmdb.org/p/exports/tv_series_ids_MONTH_DAY_2023.json.gz`

### Get list of all keyword ids
* `http://files.tmdb.org/p/exports/keyword_ids_MONTH_DAY_2023.json.gz`

---

### Details
#### Get details of the movie
* `https://api.themoviedb.org/3/movie/MOVIE_ID?api_key=API_KEY&language=en-US`

#### Get details of the tv series
* `https://api.themoviedb.org/3/tv/TV_ID?api_key=API_KEY&language=en-US`

---

### IMDB Score
APIs have limitation, IMDB information should be scraped.

#### Get IMDB Score of the tv series
* Get IMDB ID `https://api.themoviedb.org/3/tv/TV_ID/external_ids?api_key=API_KEY`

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


---

### Streaming
#### Get platforms for the movie
* `https://api.themoviedb.org/3/movie/MOVIE_ID/watch/providers?api_key=API_KEY&language=en-US`

#### Get platforms for the tv series
* `https://api.themoviedb.org/3/tv/TV_ID/watch/providers?api_key=API_KEY&language=en-US`

---

### Recommendation
#### Get recommendation of the movie
* `https://api.themoviedb.org/3/movie/TV_ID/recommendations?api_key=API_KEY&language=en-US&page=PAGE_NUM`

#### Get recommendation of the tv series
* `https://api.themoviedb.org/3/tv/TV_ID/recommendations?api_key=API_KEY&language=en-US&page=PAGE_NUM`

### Movie Model

```
id
titleOriginal
titleEn
description
imageURL
smallImageURL
status
imdbID
tmdbPopularity
productionCompanies (List of (logo, name, originCountry))
releaseDate
genres (List of genre(id, name))
tags (until decided how it should be handled automatically, should be internal use only.)
streaming { countryCode, List of streaming (logo, name), List of buy (logo, name), List of rent (logo, name)}
rate [CALCULATED]
rateCount (How many voted) [CALCULATED]
listCount (How many people listed) [CALCULATED]
popularity (Should be calculated every week, score/scoreCount/listCount or aggregated) [CALCULATED]
```

### TVSeries Model

```
id
titleOriginal
titleEn
description
imageURL
smallImageURL
status
imdbID
tmdbPopularity
totalSeasons
totalEpisodes
productionCompanies (List of (logo, name, originCountry))
firstAirDate
*networks (List of (logo, name, country))
seasons (List of (airDate, episodeCount, name, description, seasonNum, imageURL))
genres (List of genre(id, name))
tags (until decided how it should be handled automatically, should be internal use only.)
streaming { countryCode, List of streaming (logo, name), List of buy (logo, name), List of rent (logo, name)}
rate [CALCULATED]
rateCount (How many voted) [CALCULATED]
listCount (How many people listed) [CALCULATED]
popularity (Should be calculated every week, score/scoreCount/listCount or aggregated) [CALCULATED]
```
