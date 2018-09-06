### Description
Getting list of result searching manga title from page like [this](https://myanimelist.net/manga.php?q=clannad).

### Parameter
Parameter | Type | Description
--- | --- | ---
q | string | Query of your search (Min. 3 letters)
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myResult = $myScraper::searchManga('clannad');
// or
$myResult = $myScraper->searchManga('clannad');
```

### Return
JSON of a [response](method-and-response#response) with array of [search manga data model](#search-manga-data-model) as data.

#### Search Manga Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the image
id | string | ID of the manga in MyAnimeList
title | string | Title of the manga
summary | string | Short summary of the manga
type | string | Type of the manga (Manga, Novel, oneshot, etc)
volume | string | Number of manga volume
score | string | Average score of the manga