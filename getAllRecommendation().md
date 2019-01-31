### Description
Getting list of all recommendation from page like [this](https://myanimelist.net/recommendations.php?s=recentrecs&t=anime).

### Parameter
Property | Type | Description
--- | --- | ---
type | string | Either `anime` or `manga`
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myRecommendation = $myScraper::getAllRecommendation();
// or
$myRecommendation = $myScraper->getAllRecommendation();
```

### Return
Array data of [recommendation data model](#recommendation-data-model).

#### Recommendation Data Model
Property | Type | Description
--- | --- | ---
username | string | User who wrote the recommendation
date | string | Date the user wrote the recommendation
source | array | An array of [source data model](#source-data-model)
recommendation | string | Recommendation content

#### Source Data Model
Property | Type | Description
--- | --- | ---
liked | array | An array of [common data model](#common-data-model)
recommendation | array | An array of [common data model](#common-data-model)

##### Common Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the anime or manga in MyAnimeList
type | string | Either anime or manga
title | string | Name of the anime or manga
image | string |Url to the anime or manga image