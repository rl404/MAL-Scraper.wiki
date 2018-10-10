### Description
Getting additional pictures of anime or manga from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/pics).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | string | Either `anime` or `manga`
id | integer | ID of the anime or manga

### Usage
```php
$myScraper = new MalScraper();

$myPicture = $myScraper::getPicture('anime', 1);
// or
$myPicture = $myScraper->getPicture('anime', 1);
```

### Return
Array data of picture URL.