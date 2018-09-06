### Description
Getting additional information about statistic of anime or manga from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/stats).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | string | Either `anime` or `manga`
id | integer | ID of the anime or manga

### Usage
```php
$myScraper = new MalScraper();

$myStat = $myScraper::getStat('anime', 1);
// or
$myStat = $myScraper->getStat('anime', 1);
```

### Return
JSON of a [response](method-and-response#response) with [statistic data model](#statistic-data-model) as data.

#### Stat Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the genre in MyAnimeList
summary | array | An array of watching status (watching, completed, etc) and its count
score | array | An array of [score data model](#score-data-model)

#### Score Data Model
Property | Type | Description
--- | --- | ---
type | string | Given score (1-10)
vote | string | How many users give this score
percent | string | How many percentage of the vote from total vote