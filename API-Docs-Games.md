* API Key https://rawg.io/@username/apikey

### Get all genres with 6 games.
* `https://api.rawg.io/api/genres?key=API_KEY`

### Get all games
* `https://api.rawg.io/api/games?page=PAGE_NUM&key=API_KEY&metacritic=1,100`

### Get game details
* `https://api.rawg.io/api/games/GAME_ID?key=API_KEY`

### Get upcoming games separately
* `https://api.rawg.io/api/games?page=PAGE_NUM&key=API_KEY&dates=2023-03-06,2024-03-06&parent_platforms=1,2,3,6,7`

### Game Model

```
id
title
platforms (list of string)
stores (list of string)
developers (list of (name, image))
publishers (list of (name, image))
releaseDate
imageURL
smallImageURL
metacritic
metacriticByPlatform (List of (metascore, platform))
rawgID
rawgRating
*subReddit
ageRating
relatedGames (List of rawgID)
genres (list of (id, name))
tags (until decided how it should be handled automatically, should be internal use only.)
rate [CALCULATED]
rateCount (How many voted) [CALCULATED]
listCount (How many people listed) [CALCULATED]
popularity (Should be calculated every week, score/scoreCount/listCount or aggregated) [CALCULATED]
```
