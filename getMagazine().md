### Description
Getting list of manga from page like [this](https://myanimelist.net/manga/magazine/1).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | string | ID of the studio/producer in MyAnimeList
page | string | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myMagazine = $myScraper::getMagazine(1);
// or
$myMagazine = $myScraper->getMagazine(1);
```

### Return
JSON of a [response](method-and-response#response) with array of [manga data model](#manga-data-model) as data.

#### Manga Data Model
Property | Type | Description
--- | --- | ---
image | string | URL of the image
id | string | ID of the manga in MyAnimeList
title | string | Title of the manga
author | array | An array of [author data model](#author-data-model)
volume | string | Number of manga volume
source | string | On what the manga is based on (e.g: based on a manga...)
genre | array | An array of genre
synopsis | string | Synopsis of the anime
serialization | string | Name of the serialization
type | string | Type of the aime (TV, Movie, OVA, etc)
airing_start | string | Date of the airing start
member | string | How many users are the member of the anime
score | string | Average score of the anime

#### Author Data Model 
Property | Type | Description
--- | --- | ---
id | string | ID of the people in MyAnimeList
name | string | Name of the author