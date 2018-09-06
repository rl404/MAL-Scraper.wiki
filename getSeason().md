### Description
Getting list of seasonal anime from page like [this](https://myanimelist.net/anime/season/2018/spring).

### Parameter
Parameter | Type | Description
--- | --- | ---
year | integer | The year
season | string | The season (`summer`, `spring`, `winter`, or `fall`)

### Usage
```php
$myScraper = new MalScraper();

$mySeason = $myScraper::getSeason(2018, 'spring');
// or
$mySeason = $myScraper->getSeason(2018, 'spring');
```

### Return
JSON of a [response](method-and-response#response) with array of [seasonal anime data model](#seasonal-anime-data-model) as data.

#### Seasonal Anime Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the image
id | string | ID of the anime in MyAnimeList
title | string | Title of the anime
producer | array | An array of [producer data model](#producer-data-model)
episode | string | Number of anime episode
source | string | On what the anime is based on (e.g: based on a manga...)
genre | array | An array of genre
synopsis | string | Synopsis of the anime
licensor | array | An array of licensor
type | string | Type of the aime (TV, Movie, OVA, etc)
airing_start | string | Date of the airing start
member | string | How many users are the member of the anime
score | string | Average score of the anime

#### Producer Data Model 
Property | Type | Description
--- | --- | ---
id | string | ID of the producer in MyAnimeList
name | string | Name of the producer