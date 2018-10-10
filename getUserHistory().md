### Description
Getting user history from page like [this](https://myanimelist.net/history/rl404).

### Parameter
Parameter | Type | Description
--- | --- | ---
user | string | Username
type | string | (Optional) either `anime` or `manga` (show both for default)

### Usage
```php
$myScraper = new MalScraper();

$myUserHistory = $myScraper::getUserHistory('rl404');
// or
$myUserHistory = $myScraper->getUserHistory('rl404');
```

### Return
Array data of [history data model](#history-data-model).

#### History Data Model
Property | Type | Description
--- | --- | ---
id | string | Anime or manga ID in MyAnimeList
title | string | Anime or manga title
type | string | Anime or manga
progress | string | Watch or read progress update
date | string | Update date