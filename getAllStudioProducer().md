### Description
Getting list of all anime studio/producer from page like [this](https://myanimelist.net/anime/producer).

### Parameter
No parameter

### Usage
```php
$myScraper = new MalScraper();

$myStudio = $myScraper::getAllStudio();
// or
$myStudio = $myScraper->getAllStudio();
```

### Return
JSON of a [response](method-and-response#response) with array of [studio data model](#studio-data-model) as data.

#### Studio Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the studio/producer in MyAnimeList
name | string | Name of the studio/producer
count | string | How many anime produced by this studio/producer