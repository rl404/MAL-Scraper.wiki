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
Array data of [statistic data model](#statistic-data-model).

#### Stat Data Model
Property | Type | Description
--- | --- | ---
summary | array | An array of watching status (watching, completed, etc) and its count
score | array | An array of [score data model](#score-data-model)
user | array | An array of [user data model](#user-data-model)

#### Score Data Model
Property | Type | Description
--- | --- | ---
type | string | Given score (1-10)
vote | string | How many users give this score
percent | string | How many percentage of the vote from total vote

#### User Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to user image
username | string | Username
score | string | Score given by the user
status | string | Status set by the user (watching, completed, on-hold, etc)
episode | string | Number of watched episode
date | string | Date the user update