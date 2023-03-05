### Get All Anime List
`https://api.jikan.moe/v4/top/anime?page=PAGE_NUM`

### Get Full Anime Details
`https://api.jikan.moe/v4/anime/ANIME_ID/full`

### Get Anime Genres
`https://api.jikan.moe/v4/genres/anime`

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
producers
studios 
genres (List of genre (id, name))
themes (List of genre (id, name))
demographics (List of genre (id, name))
relations (List of anime/manga (malID, type, name, relation)[If anime redirect]) 
streaming (List of (name, url))
tags (until decided how it should be handled automatically, should be internal use only.)
rate [CALCULATED]
rateCount (How many voted) [CALCULATED]
listCount (How many people listed) [CALCULATED]
popularity (Should be calculated every week, score/scoreCount/listCount or aggregated) [CALCULATED]
```