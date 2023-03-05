# [Project-Consumer-Backend](https://github.com/MrNtlu/Project-Consumer-Backend)

### Frameworks & Database
- Django/Python & PostgreSQL

### Todo
- [ ] Implement JWT Token with Refresh token
- [ ] Search for security
- [ ] Rate limiting

### Deployment Options
#### Django & PostgreSQL
- pythonanywhere.com
- fly.io
- render.com
- https://appliku.com/

### Things to Search
- Elastic Search
- How to implement level system
  * Check triggers
- Upcoming & currently airing games/tvseries-movies/anime
  * Check them regularly and update them if there is a change.


### Docs
- Caching https://docs.djangoproject.com/en/4.1/topics/cache/#redis
- Password Hasher https://docs.djangoproject.com/en/4.1/topics/auth/passwords/#scrypt-usage
- https://medium.com/swlh/email-verified-user-registration-and-password-reset-in-django-ffb9b30939a8


### References
- https://github.com/MrNtlu/GraduationProject-Backend
- https://github.com/MrNtlu/AnimeMangaHub-Backend
- https://github.com/MrNtlu/MySiteDjango

### Libraries
- djangorestframework
- django-rest-swagger
- django-filter
- django-import-export

# Model Ideas

User
```
id
username
password
passwordResetToken
userType (Premium etc.)
createdAt
updatedAt
fcmToken
refreshToken
isMailNotificationAllowed
isAppNotificationAllowed
isOAuthUser
OAuthType
```

Content (Anime - TVSeries/Movie - Games)
```
id
title
description
releaseDate
imagePath
showcaseImages
imdbID/malID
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

Status Enum
```
Active 0 (Watching/Playing)
Finished 1
Dropped 2
```

GameList
```
id
userID
gameID
rate
timesFinished
status (StatusEnum)
achievementStatus (% of game finished nullable)
createdAt
updatedAt
```

MovieWatchList
```
id
userID
movieID
rate
timesFinished
status (StatusEnum)
createdAt
updatedAt
```

TVSeriesWatchList
```
id
userID
tvID
rate
timesFinished
status (StatusEnum)
watchedEpisodes
createdAt
updatedAt
```

AnimeWatchList
```
id
userID
animeID
rate
timesFinished
status (StatusEnum)
watchedEpisodes
createdAt
updatedAt
```

ConsumeLater
```
id
userID
contentID
order (Consume order)
note (Nullable, note that user can leave for themselves.)
```

More...