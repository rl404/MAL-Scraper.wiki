### Description
Getting additional recommendation from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/userrecs).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | integer | ID of the anime or manga

### Usage
```php
$myScraper = new MalScraper();

$myAnimeRecommendation = $myScraper::getAnimeRecommendation(1);
// or
$myMangaRecommendation = $myScraper->getMangaRecommendation(1);
```

### Return
Array data of [recommendation data model](#recommendation-data-model).

#### Recommendation Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the anime or manga in MyAnimeList
title | string | Name of the anime or manga
image | string | URL to the user image
username | string | Username
recommendation | string | Recommendation content 
other | array | An array with `username` and `recommendation` as key value