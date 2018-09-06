### Description
Getting list of all manga genre from page like [this](https://myanimelist.net/manga.php).

### Parameter
No parameter

### Usage
```php
$myScraper = new MalScraper();

$myMangaGenre = $myScraper::getAllMangaGenre();
// or
$myMangaGenre = $myScraper->getAllMangaGenre();
```

### Return
JSON of a [response](method-and-response#response) with array of [manga genre data model](#manga-genre-data-model) as data.

#### Manga Genre Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the genre in MyAnimeList
name | string | Name of the genre
count | string | How many manga has this genre