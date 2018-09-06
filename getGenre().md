### Description
Getting list of anime or manga from page like [this](https://myanimelist.net/anime/genre/1).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | string | Either `anime` or `manga`
id | string | ID of the genre in MyAnimeList
page | string | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myGenre = $myScraper::getGenre('anime', 1);
// or
$myGenre = $myScraper->getGenre('anime', 1);
```

### Return
JSON of a [response](method-and-response#response) with array of [anime data model](#anime-data-model) or [manga data model](#manga-data-model) as data (depend on your parameter `type`).

#### Anime Data Model
Property | Type | Description
--- | --- | ---
image | string | URL of the image
id | string | ID of the anime in MyAnimeList
title | string | Title of the anime
producer | array | An array of [common data model](#common-data-model)
episode | string | Number of anime episode
source | string | On what the anime is based on (e.g: based on a manga...)
genre | array | An array of genre
synopsis | string | Synopsis of the anime
licensor | array | An array of licensor
type | string | Type of the aime (TV, Movie, OVA, etc)
airing_start | string | Date of the airing start
member | string | How many users are the member of the anime
score | string | Average score of the anime

#### Manga Data Model
Property | Type | Description
--- | --- | ---
image | string | URL of the image
id | string | ID of the manga in MyAnimeList
title | string | Title of the manga
author | array | An array of [common data model](#common-data-model)
volume | string | Number of manga volume
source | string | On what the manga is based on (e.g: based on a manga...)
genre | array | An array of genre
synopsis | string | Synopsis of the anime
serialization | string | Name of the serialization
type | string | Type of the aime (TV, Movie, OVA, etc)
airing_start | string | Date of the airing start
member | string | How many users are the member of the anime
score | string | Average score of the anime

#### Common Data Model 
Property | Type | Description
--- | --- | ---
id | string | ID of the studio/producer/people in MyAnimeList
name | string | Name of the studio/producer/people