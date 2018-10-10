### Description
Getting additional pictures of character from page like [this](https://myanimelist.net/character/1/Spike_Spiegel/pictures).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | integer | ID of the character

### Usage
```php
$myScraper = new MalScraper();

$myPicture = $myScraper::getCharacterPicture(1);
// or
$myPicture = $myScraper->getCharacterPicture(1);
```

### Return
Array data of picture URL.