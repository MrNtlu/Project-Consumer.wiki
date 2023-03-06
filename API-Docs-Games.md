### Get all genres with 6 games.
* `https://api.rawg.io/api/genres?key=API_KEY`

### Get all tags with 6 games 
* `https://api.rawg.io/api/tags?key=API_KEY&page=PAGE_NUM`
Example Response
```JSON
{
   "id":131,
   "name":"Fast-Paced",
   "slug":"fast-paced",
   "games_count":10630,
   "image_background":"https://media.rawg.io/media/games/eb2/eb24800b4491701eca481e7c990bce4a.jpg",
   "language":"eng",
   "games":[
      {
         "id":4291,
         "slug":"counter-strike-global-offensive",
         "name":"Counter-Strike: Global Offensive",
         "added":14727
      },
      {
         "id":2454,
         "slug":"doom",
         "name":"DOOM (2016)",
         "added":12049
      },
      {
         "id":3272,
         "slug":"rocket-league",
         "name":"Rocket League",
         "added":11126
      },
      ...
   ]
}
```

### Get all games
* `https://api.rawg.io/api/games?page=PAGE_NUM&key=API_KEY&metacritic=1,100`

### Get game details
* `https://api.rawg.io/api/games/GAME_ID?key=API_KEY`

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
genres (list of (id, name))
tags (until decided how it should be handled automatically, should be internal use only.)
rate [CALCULATED]
rateCount (How many voted) [CALCULATED]
listCount (How many people listed) [CALCULATED]
popularity (Should be calculated every week, score/scoreCount/listCount or aggregated) [CALCULATED]
```
