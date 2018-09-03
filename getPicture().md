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

$myPicture = $myScraper::getPicture();
// or
$myPicture = $myScraper->getPicture();
```

### Return
JSON of a [response](response-data) with picture URL as data.