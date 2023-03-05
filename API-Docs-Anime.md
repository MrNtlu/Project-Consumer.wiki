### Get All Anime List
`https://api.jikan.moe/v4/top/anime?page=PAGE_NUM`

### Get Full Anime Details
`https://api.jikan.moe/v4/anime/ANIME_ID/full`

### Get Anime Genres
`https://api.jikan.moe/v4/genres/anime`

### Get Anime Streaming
`https://api.jikan.moe/v4/anime/ANIME_ID/streaming`

### Get Anime Reviews
`https://api.jikan.moe/v4/anime/ANIME_ID/reviews`

### Get Anime News (Use API don't keep in DB)
`https://api.jikan.moe/v4/anime/ANIME_ID/news`

### Anime Model
```
id
title
titleEn
description
imageURL
smallImageURL
malID
malScore
malScoredBy
releaseDate
*trailer
showcaseImages
type
source
episodes
status
isCurrentlyAiring
aired (*from, *to, from(day, month, year), *to(day, month, year))
ageRating



language
type (Movie, Game, TV Series, Anime(if needed), etc.)
genreIds (list)
tags (until decided how it should be handled automatically, should be internal use only.)
externalScore 
externalScoreType (Metacritics/Imdb etc.)
seasons (Custom model releaseDate, episodes, seasonNum. If movie or game episode and seasonNum is 1)
rate [CALCULATED]
rateCount (How many voted) [CALCULATED]
listCount (How many people listed) [CALCULATED]
popularity (Should be calculated every week, score/scoreCount/listCount or aggregated) [CALCULATED]
```