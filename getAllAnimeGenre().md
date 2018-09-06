### Description
Getting list of all anime genre from page like [this](https://myanimelist.net/anime.php).

### Parameter
No parameter

### Usage
```php
$myScraper = new MalScraper();

$myAnimeGenre = $myScraper::getAllAnimeGenre();
// or
$myAnimeGenre = $myScraper->getAllAnimeGenre();
```

### Return
JSON of a [response](method-and-response#response) with array of [anime genre data model](#anime-genre-data-model) as data.

#### Anime Genre Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the genre in MyAnimeList
name | string | Name of the genre
count | string | How many anime has this genre