### Description
Getting additional review from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/reviews).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | integer | ID of the anime
page | integer | (Optional) Page number of the review (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myReview = $myScraper::getAnimeReview(1);
// or
$myReview = $myScraper->getAnimeReview(1);
```

### Return
Array data of [review data model](#review-data-model).

#### Review Data Model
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