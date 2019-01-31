### Description
Getting anime or manga recommendation from page like [this](https://myanimelist.net/recommendations/anime/1-205).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | string | Either anime or manga
id1 | string | ID of the main animne or manga in MyAnimeList
id2 | string | ID of the recommended anime or manga in MyAnimeList

### Usage
```php
$myScraper = new MalScraper();

$myRecommendation = $myScraper::getRecommendation('anime', 1, 205);
// or
$myRecommendation = $myScraper->getRecommendation('anime', 1, 205);
```

### Return
Array data of [recommendation data model](#recommendation -data-model).

#### Recommendation Data Model
Property | Type | Description
--- | --- | --
source | array | An array of [source data model](#source-data-model)
recommendation | array | An array with `username` and `recommendation` as key value

#### Source Data Model
Property | Type | Description
--- | --- | ---
liked | array | An array of [common data model](#common-data-model)
recommendation | array | An array of [common data model]((#common-data-model)

##### Common Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the anime or manga in MyAnimeList
title | string | Name of the anime or manga
type | string | Either anime or manga
image | string | Url to the anime or manga image