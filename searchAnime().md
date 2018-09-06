### Description
Getting list of result searching anime title from page like [this](https://myanimelist.net/anime.php?q=clannad).

### Parameter
Parameter | Type | Description
--- | --- | ---
q | string | Query of your search (Min. 3 letters)
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myResult = $myScraper::searchAnime('clannad');
// or
$myResult = $myScraper->searchAnime('clannad');
```

### Return
JSON of a [response](method-and-response#response) with array of [search anime data model](#search-anime-data-model) as data.

#### Search Anime Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the image
id | string | ID of the anime in MyAnimeList
title | string | Title of the anime
summary | string | Short summary of the anime
type | string | Type of the anime (TV, Movie, OVA, etc)
episode | string | Number of anime episode
score | string | Average score of the anime