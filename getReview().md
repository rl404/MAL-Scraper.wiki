### Description
Getting additional review from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/reviews).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | string | Either `anime` or `manga`
id | integer | ID of the anime/manga
page | integer | (Optional) Page number of the review (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myReview = $myScraper::getReview('anime', 1);
// or
$myReview = $myScraper->getReview('anime', 1);
```

### Return
Array data of [anime review data model](#anime-review-data-model) or [manga review data model](#manga-review-data-model) depend on the `type`.

#### Anime Review Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the review in MyAnimeList
username | string | Username
image | string | URL to the user image
helpful | string | Number of user who vote helpful
date | array | `date` and `time` as key array
episode | string | Number of anime episode watched by the user
score | array | `overall`, `story`, `animation`, `sound`, `character`, and `enjoyment` as key array
review | string | Review content 

#### Manga Review Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the review in MyAnimeList
username | string | Username
image | string | URL to the user image
helpful | string | Number of user who vote helpful
date | array | `date` and `time` as key array
chapter | string | Number of manga chapter read by the user
score | array | `overall`, `story`, `art`, `character`, and `enjoyment` as key array
review | string | Review content 