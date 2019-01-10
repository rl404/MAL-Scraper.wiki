### Description
Getting episode list from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/episode).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | integer | ID of the anime
page | integer | (Optional) Page number of the episode list (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myEpisode = $myScraper::getEpisode(1);
// or
$myEpisode = $myScraper->getEpisode(1);
```

### Return
Array data of [episode data model](#episode-data-model).

#### Episode Data Model
Property | Type | Description
--- | --- | ---
episode | string | Episode number
link | string | Link to watch the episode (in MyAnimeList)
title | string | Episode English title
japanese_title | string | Episode Japanese title
aired | string | Date the episode aired