### Description
Getting list of all manga magazine from page like [this](https://myanimelist.net/manga/magazine).

### Parameter
No parameter

### Usage
```php
$myScraper = new MalScraper();

$myMagazine= $myScraper::getAllMagazine();
// or
$myMagazine = $myScraper->getAllMagazine();
```

### Return
Array data of [magazine data model](#magazine-data-model).

#### Magazine Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the magazine in MyAnimeList
name | string | Name of the magazine
count | string | How many manga produced/serialized by this manga