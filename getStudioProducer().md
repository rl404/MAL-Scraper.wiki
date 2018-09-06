### Description
Getting list of anime from page like [this](https://myanimelist.net/anime/producer/1).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | string | ID of the studio/producer in MyAnimeList
page | string | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myStudio = $myScraper::getStudioProducer(1);
// or
$myStudio = $myScraper->getStudioProducer(1);
```

### Return
JSON of a [response](method-and-response#response) with array of [anime data model](#anime-data-model) as data.

#### Anime Data Model
Property | Type | Description
--- | --- | ---
image | string | URL of the image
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